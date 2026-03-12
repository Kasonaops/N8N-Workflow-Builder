# Code Node Patterns & Learnings

> **Dokumentations-Quelle**: Diese Infos wurden im Chat zwischen Claude und Clara entwickelt.
> **Verlinkt von**: [SKILL.md](../SKILL.md)
> **Insertion Point**: Bitte als neue Sektion in `references/codenodes_HoI.md` oder neuer Datei hinzufügen.
> **Update-Hinweis**: Dieser Abschnitt wird laufend mit neuen Patterns und Learnings ergänzt.

---

## Aktueller Focus: Batch Processing für Quality Checker

### Problem
Der Quality Checker AI Agent wurde bisher pro Ticker aufgerufen (Loop), was mehrere API-Durchläufe bedeutet.

### Lösung: Single-Pass Batch Processing

**Pattern**: Eine Code-Node vor dem AI Agent, die alle Daten bündelt.

```javascript
// Code Node: Batch Tickers for Quality Checker
// Kombiniert: Deduplizierung + Vorbereitung für single AI Run

const allEarnings = $input.all().map(item => item.json);

// Hole die Portfolio-ID
const portfolioId = $('Customer_ID').first().json['Portfolio ID'];

// 1. Deduplizierung (aus alter Code Node)
const uniqueEarnings = [];
const seenEvents = new Set();

for (const earning of allEarnings) {
  const identifier = `${earning.matched_ticker}_${earning.date}`;
  
  if (earning.matched_ticker && !seenEvents.has(identifier)) {
    seenEvents.add(identifier);
    uniqueEarnings.push(earning);
  }
}

// Falls keine Übereinstimmungen
if (uniqueEarnings.length === 0) {
  return [{
    json: {
      grouped_earnings: [],
      ticker_batch: [],
      display_summary: "Keine Übereinstimmung",
      total_earnings_found: 0,
      portfolio_id: portfolioId,
      processed_at: new Date().toISOString()
    }
  }];
}

// 2. Erstelle ticker_batch mit Datum (für single AI Run)
const tickerBatch = uniqueEarnings.map(e => ({
  ticker: e.matched_ticker,
  earnings_date: e.date,
  matched: true
}));

// 3. Display Summary (für Fallback/Kurzübersicht)
const displaySummary = uniqueEarnings.map(e => `${e.matched_ticker} (${e.date})`).join(", ");

// 4. Output für Quality Checker Agent
return [{
  json: {
    // CIO Analysis aus Podcast Runs
    cio_analysis: $('D2_SB_Get_Podcast_Runs').first().json.cio_analysis || '',
    
    // Für Deduplizierung
    grouped_earnings: uniqueEarnings,
    
    // NEU: Strukturiertes Array für batch processing
    ticker_batch: tickerBatch,
    total_earnings_found: tickerBatch.length,
    
    // Summary
    display_summary: displaySummary,
    
    // Metadaten
    portfolio_id: portfolioId,
    processed_at: new Date().toISOString()
  }
}];
```

### Warum das funktioniert

| Vorher | Nachher |
|--------|---------|
| Loop über N Ticker | 1 Durchlauf mit allen Tickern |
| N x API-Calls | 1 x API-Call |
| Längere Laufzeit | Schnellere Ausführung |
| Mehr Kosten | Geringere Kosten |

### Anwendungsfall in `2.1.1.3_Portfolio-Briefing Testing v2.2b`

- **Eingangsdaten**: Earnings aus EODHD API + Portfolio-Ticker
- **Verarbeitung**: Matching + Deduplizierung
- **Ausgabe**: Strukturiertes Array für Quality Checker Agent
- **Position**: Zwischen `Code in JavaScript` und `A3_Quality_Checker`

---

## Learnings aus diesem Chat

### 1. Batch-Processing bevorzugen
Wenn der gleiche AI Agent mehrmals mit ähnlichen Daten läuft,宁可 eine Code-Node davor, die alle Daten bündelt.

### 2. Deduplizierung ist essentiell
Bevor Daten an den Agenten gehen, sollten Duplikate entfernt werden (basierend auf eindeutigen Identifikatoren wie `ticker_datum`).

### 3. Strukturiertes JSON vs Strings
- **Strings** (`display_summary`): Gut für einfache Übersichten
- **Strukturiertes JSON** (`ticker_batch`): Besser für komplexe Verarbeitung im Agent

### 4. Immer Fallback-Werte definieren
```javascript
$('NodeName').first().json.field || 'default_value'
```
Verhindert Fehler wenn Felder fehlen.

### 5. Portfolio-ID immer mitführen
Bei mehrstufigen Workflows die Portfolio-ID durchreichen für Debugging und Tracking.

---

## Zukünftige Erweiterungen

- [ ] Dieser Pattern anwenden auf andere mehrfache AI-Agent-Durchläufe
- [ ] Template-Code für ähnliche Batch-Szenarien erstellen
- [ ] Performance-Messung: Vorher/Nachher Vergleich
