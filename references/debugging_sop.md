# n8n Workflow Debugging SOP

Standardisierte Vorgehensweise zum Debuggen fehlerhafter n8n Workflows. Die KI stellt dem Nutzer gezielte Fragen und fordert konkreten Input (Execution-Daten, Logs, JSON), um das Problem effizient einzugrenzen und zu lösen.

---

## Phase 1: Problem-Erfassung

Stelle dem Nutzer **alle** folgenden Fragen, bevor du mit der Analyse beginnst:

### Pflicht-Fragen
1. **Welcher Workflow ist betroffen?** — Name oder ID des Workflows.
2. **Was genau funktioniert nicht?** — Fehlermeldung, unerwartetes Verhalten, leere Outputs, etc.
3. **Wurde der Workflow manuell getestet oder automatisch getriggert?** — Unterschied ist wichtig, da Timing-Probleme (z. B. Supabase-Sync) nur bei automatischen Runs auftreten können.
4. **Wurde kürzlich etwas am Workflow geändert?** — Neue Nodes, umbenannte Nodes, geänderte Expressions, etc.

---

## Phase 2: Daten einfordern

Fordere den Nutzer auf, folgende Daten bereitzustellen. Erkläre genau, wo sie zu finden sind.

### 2.1 Execution-Übersicht
> Gehe in n8n → Workflow öffnen → **Executions** Tab → Wähle die fehlerhafte Execution aus.

Benötigt:
- **Status** der Execution (Error, Success, Running, Cancelled)
- **Zeitstempel** — wann wurde der Run gestartet?
- **Wie wurde getriggert?** — Manuell, Webhook, Schedule, anderer Workflow?

### 2.2 Node-Level Input & Output (JSON)
> Klicke in der fehlerhaften Execution auf den **betroffenen Node** → Wechsle zwischen **Input** und **Output** Tab.

Fordere den Nutzer auf:
```
Bitte kopiere für den fehlerhaften Node:
1. Den INPUT (Klick auf "Input" Tab → JSON kopieren)
2. Den OUTPUT (Klick auf "Output" Tab → JSON kopieren)
3. Falls Error: Die vollständige Fehlermeldung
```

> [!TIP]
> In n8n kann man direkt auf den JSON-Tab klicken und dann "Copy" drücken, um den gesamten Input oder Output auf einmal zu kopieren.

### 2.3 Upstream-Daten prüfen
Wenn der Output eines Nodes leer ist (`[]` oder `empty`), fordere auch den **Output des vorherigen Nodes** an:
```
Der Output dieses Nodes ist leer. Bitte gehe einen Node zurück
und kopiere dessen Output, damit wir sehen, ob die Daten dort
schon fehlen, oder erst in diesem Node verloren gehen.
```

### 2.4 Workflow-JSON (bei komplexen Problemen)
> Gehe zu **Workflow** → **⋯ Menü** → **Download as JSON**.

```
Bitte lade den Workflow als JSON herunter und teile die Datei,
damit ich die gesamte Struktur, Connections und Expressions prüfen kann.
```

---

## Phase 3: Analyse-Checkliste

Gehe systematisch durch diese Kategorien:

### 3.1 Datenfluss-Probleme
| Symptom | Häufige Ursache | Lösung |
|---------|----------------|--------|
| Node-Output ist leer | Vorgelagerter Node liefert keine Daten, Filter zu strikt, falscher Zeitraum | Upstream-Output prüfen, Filter-Bedingungen checken |
| Zu viele Items (z. B. 200 statt 14) | Get Many Rows wird für jeden eingehenden Item einzeln ausgeführt | **Code Node** vor dem Get-Node einfügen, der Input zu einem einzelnen Objekt zusammenfasst, ODER `Execute Once` aktivieren |
| Doppelte/dreifache Nachrichten | Node wird mehrfach getriggert (z. B. durch mehrere Items im Batch) | Prüfen ob Batch-Verarbeitung korrekt konfiguriert ist, ggf. Items vorher batchen |
| Falsches Feld wird referenziert | Expression verweist auf Feldname, der nicht existiert (z. B. `$json.zeitraum` statt `$json.output_frequency`) | Tatsächliche Feldnamen im Output-JSON prüfen |

### 3.2 Timing- & Synchronisations-Probleme
| Symptom | Häufige Ursache | Lösung |
|---------|----------------|--------|
| Supabase-Abfrage liefert leere Ergebnisse obwohl Daten vorhanden | Daten wurden gerade erst geschrieben, noch nicht synchronisiert | **Wait Node** (z. B. 5–10 Sekunden) zwischen Schreib- und Lese-Operation einfügen |
| Workflow B startet, bevor Workflow A fertig ist | Workflow A triggert B zu früh | Wait Node am Anfang von Workflow B einfügen ODER Webhook statt Auto-Trigger nutzen |
| Leere Results obwohl Datenbank Daten enthält | Race Condition zwischen Insert und Select | Wait Node einfügen, Ausführungsreihenfolge prüfen |

### 3.3 Batch- & Loop-Probleme
| Symptom | Häufige Ursache | Lösung |
|---------|----------------|--------|
| Code Node nach Agent wird pro Item statt einmal ausgeführt | Items werden nicht vorher gebatcht | Items VOR dem Agent batchen, NACH dem Agent nur noch Label setzen |
| SplitInBatches verarbeitet nur erstes Item | Loop-Körper verbindet nicht zurück zum SplitInBatches-Node | Return-Connection hinzufügen |
| Agent macht 5 Runs statt einen | Jedes Item triggert einen separaten Agent-Run | Items zu einem einzigen Input zusammenfassen |

### 3.4 If-Node & Filter-Probleme
| Symptom | Häufige Ursache | Lösung |
|---------|----------------|--------|
| If-Node routet immer auf `true` | Keine Conditions konfiguriert (leerer If-Node) | Tatsächliche Bedingungen einfügen |
| Falsche Items werden weitergeleitet | Filter-Bedingung erfasst ungewollte Daten (z. B. Newsletter statt Podcast) | Filter-Bedingung anpassen, z. B. Typ-Prüfung hinzufügen (`type === 'podcast'`) |
| Rejected Items werden trotzdem weiterverarbeitet | Upstream-Workflow leitet weiter obwohl gecancelt | Prüfen ob der auslösende Workflow korrekt auf Cancellation reagiert |

### 3.5 Quality Check & Rejected-Probleme
| Symptom | Häufige Ursache | Lösung |
|---------|----------------|--------|
| Telegram-Nachricht wird mehrfach gesendet (z. B. 3x für ein Portfolio) | Quality Check zeigt "rejected" obwohl korrekt verlinkt, oder Race Condition bei Supabase-Sync | Wait Node (5-10s) nach Supabase-Insert einfügen, Input/Output prüfen |
| Quality Check zeigt "falsch verlinkt" aber Verlinkung ist korrekt | Daten wurden noch nicht in Supabase synchronisiert zur Zeit der Abfrage | Wait Node vor dem Quality Check einfügen, Abfrage erneut ausführen |
| Quality Check zeigt leeren Output ("empty") obwohl Daten in Supabase | Query wird getriggert bevor Supabase-Insert abgeschlossen ist | Wait Node zwischen Insert und Select einfügen |
| Code Node nach Agent wird 5x ausgeführt statt 1x | Jeder Ticker triggert separaten Agent-Run, Batch-Verarbeitung fehlt | **Items VOR dem Agent batchen**, nach dem Agent nur noch Label setzen (nicht nochmal zusammenfassen) |

### 3.6 Supabase-spezifische Probleme
| Symptom | Häufige Ursache | Lösung |
|---------|----------------|--------|
| Leere Results obwohl Daten geschrieben wurden | Supabase-Replikation braucht Zeit, asynchrone Verarbeitung | Wait Node (5-15s) nach dem Schreiben einfügen |
| Mehrfache Einträge mit gleichem Namen bei Retry | Nach Fehler wurden alte Einträge nicht gelöscht vor Retry | Alte Einträge löschen vor neuem Run, oder dedup-Logik implementieren |
| Get Many Rows liefert 200+ statt 14 Items | Get-Node wird für jeden eingehenden Item erneut ausgeführt | Code Node einfügen der Input zu einem Objekt zusammenfasst, ODER `Execute Once` aktivieren |

---

## Phase 4: Lösungsfindung

### 4.1 Diagnosebericht erstellen
Fasse die Findings zusammen:
```
## Diagnose

**Betroffener Workflow:** [Name]
**Betroffene(r) Node(s):** [Node-Namen]
**Root Cause:** [Kurze Beschreibung der Ursache]
**Kategorie:** [Datenfluss | Timing | Batch/Loop | Filter | Expression | Sonstiges]

## Vorgeschlagene Lösung
1. [Schritt 1]
2. [Schritt 2]
...
```

### 4.2 Fix implementieren
- Nutze den n8n-Skill zum Implementieren des Fixes (PUT-Request auf bestehenden Workflow).
- **Immer inkrementell testen** — einen Fix nach dem anderen, nicht mehrere gleichzeitig.

### 4.3 Fix verifizieren
Nach dem Fix:
```
Bitte führe den Workflow einmal manuell aus und teile mir:
1. Hat der betroffene Node jetzt den korrekten Output?
2. Läuft der Workflow bis zum Ende durch?
3. Ist das finale Ergebnis (z. B. Telegram-Nachricht, E-Mail, Supabase-Eintrag) korrekt?
```

---

## Phase 5: Learnings dokumentieren

### 5.1 Learnings-Eintrag erstellen
Nach jedem gelösten Bug: Erstelle einen Eintrag in der Learnings-Datei des n8n-Skills.

Format:
```markdown
### [Datum] — [Kurztitel des Problems]
- **Workflow:** [Name]
- **Problem:** [Was war kaputt?]
- **Root Cause:** [Warum war es kaputt?]
- **Fix:** [Was wurde geändert?]
- **Lesson:** [Was sollte in Zukunft beachtet werden?]
```

### 5.2 Skill aktualisieren
Falls das Problem eine generelle Falle aufdeckt, die noch nicht im Skill dokumentiert ist:
- Füge eine neue Rule zum `SKILL.md` oder `pitfalls.md` hinzu.
- Referenziere das Learning, damit zukünftige Fehler derselben Art direkt erkannt werden.

> [!IMPORTANT]
> **Jeder behobene Bug ist eine Chance, den Skill zu verbessern.** Wenn ein Problem einmal aufgetreten ist und gelöst wurde, sollte die KI beim nächsten ähnlichen Problem die Lösung direkt kennen. Dafür müssen Learnings dokumentiert und im Skill referenziert werden.

---

## Quick Reference: Was vom Nutzer anfordern?

| Situation | Anfordern |
|-----------|-----------|
| Workflow bricht mit Fehler ab | Fehlermeldung + Input/Output des fehlerhaften Nodes |
| Output ist leer oder falsch | Output des Nodes + Output des vorherigen Nodes |
| Doppelte Ausführung / Mehrfache Nachrichten | Execution-Liste (wie oft gelaufen?) + Trigger-Typ |
| Timing-Verdacht | Wie wurde getriggert? Manuell oder automatisch? |
| Quality Check zeigt "rejected" aber sollte korrekt sein | War die Execution automatisch oder manuell? Wait Node einfügen |
| Komplexes / unklares Problem | Workflow-JSON Export + Execution-Details |
| Nach dem Fix | Neuen Test-Run + finales Ergebnis teilen |
