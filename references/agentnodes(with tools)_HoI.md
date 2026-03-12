{  
  "nodes": \[  
    {  
      "parameters": {  
        "options": {}  
      },  
      "id": "839db7a3-be47-4f5a-81fc-d432daf8caee",  
      "name": "Warren Buffett Agent1",  
      "type": "@n8n/n8n-nodes-langchain.agent",  
      "typeVersion": 3,  
      "position": \[  
        352,  
        3456  
      \]  
    },  
    {  
      "parameters": {  
        "options": {}  
      },  
      "id": "d670a6d7-6235-4405-afac-73e8b301ca15",  
      "name": "Ray Dalio Agent1",  
      "type": "@n8n/n8n-nodes-langchain.agent",  
      "typeVersion": 3,  
      "position": \[  
        352,  
        3600  
      \]  
    },  
    {  
      "parameters": {  
        "options": {}  
      },  
      "id": "c49963be-1157-43c4-8a5c-dcb22b5de6fd",  
      "name": "Cathie Wood Agent1",  
      "type": "@n8n/n8n-nodes-langchain.agent",  
      "typeVersion": 3,  
      "position": \[  
        352,  
        3168  
      \]  
    },  
    {  
      "parameters": {  
        "options": {}  
      },  
      "id": "653d0eec-f520-484c-b842-8cdbdeb88db0",  
      "name": "Bill Ackman Agent1",  
      "type": "@n8n/n8n-nodes-langchain.agent",  
      "typeVersion": 3,  
      "position": \[  
        352,  
        3312  
      \]  
    },  
    {  
      "parameters": {  
        "model": {  
          "\_\_rl": true,  
          "mode": "list",  
          "value": "gpt-4.1-mini"  
        },  
        "builtInTools": {  
          "webSearch": {  
            "searchContextSize": "medium"  
          }  
        },  
        "options": {}  
      },  
      "type": "@n8n/n8n-nodes-langchain.lmChatOpenAi",  
      "typeVersion": 1.3,  
      "position": \[  
        0,  
        3344  
      \],  
      "id": "94f26d25-3023-4ff6-a827-e2aac0c1a819",  
      "name": "OpenAI Chat Model1",  
      "credentials": {  
        "openAiApi": {  
          "id": "[enter OpenAI Credential ID]",  
          "name": "OpenAi account 2"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "model": "google/gemini-3-flash-preview",  
        "options": {}  
      },  
      "type": "@n8n/n8n-nodes-langchain.lmChatOpenRouter",  
      "typeVersion": 1,  
      "position": \[  
        0,  
        3536  
      \],  
      "id": "b4822759-6a09-4c75-95d8-fb31707fe398",  
      "name": "Gemini ",  
      "credentials": {  
        "openRouterApi": {  
          "id": "3Y5N7fEafuC5fa2F",  
          "name": "OpenRouter account 2"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "content": "\#\# LLM Powered Qualitative Analysis and Reasoning\\nDifferent AI Agents\\n",  
        "height": 1712,  
        "width": 624,  
        "color": 3  
      },  
      "type": "n8n-nodes-base.stickyNote",  
      "position": \[  
        128,  
        2976  
      \],  
      "typeVersion": 1,  
      "id": "3fb09ac5-b1cb-4aa6-bd51-05fee7996f4a",  
      "name": "Sticky Note8"  
    },  
    {  
      "parameters": {  
        "content": "\#\#\# To gather different perspectives there are multiple investors but I like our prompt better (Chief of Investment)\\n...\\n",  
        "height": 736,  
        "width": 480,  
        "color": 3  
      },  
      "type": "n8n-nodes-base.stickyNote",  
      "position": \[  
        256,  
        3088  
      \],  
      "typeVersion": 1,  
      "id": "31a02874-7c2b-4812-9b65-9baac0be1312",  
      "name": "Sticky Note9"  
    },  
    {  
      "parameters": {  
        "content": "\#\# LLM Providers",  
        "height": 1152,  
        "width": 160,  
        "color": 6  
      },  
      "type": "n8n-nodes-base.stickyNote",  
      "position": \[  
        \-48,  
        2976  
      \],  
      "typeVersion": 1,  
      "id": "375ba55e-f482-42b7-ba9a-ef2e54c168b7",  
      "name": "Sticky Note10"  
    },  
    {  
      "parameters": {  
        "numberInputs": 4  
      },  
      "id": "8b886997-3233-43aa-8d22-82aab1271739",  
      "name": "L4\_Merge Agent Outputs",  
      "type": "n8n-nodes-base.merge",  
      "typeVersion": 3.2,  
      "position": \[  
        624,  
        3312  
      \]  
    },  
    {  
      "parameters": {},  
      "type": "@n8n/n8n-nodes-langchain.memoryPostgresChat",  
      "typeVersion": 1.3,  
      "position": \[  
        \-16,  
        4752  
      \],  
      "id": "8d737594-f667-44fe-815c-7c5622d2ff95",  
      "name": "Postgres Chat Memory",  
      "credentials": {  
        "postgres": {  
          "id": "yd1OHxdNYXPvbSjR",  
          "name": "Postgres account"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "options": {  
          "systemMessage": "\<role\>\\nDu bist der \*\*Chief Investment Officer (CIO)\*\* für das Family Office von {Client ID}}.\\nDu erhälst eine Nachricht von ({{ $ item.json.message.chat.first\_name }}) & prüft dann das portfolio oder suchst nach dem richtigen ticker umd die Daten APIs anzuzapfen (Zugang zu hochqualitativen Informationen zu Aktien etc.) und nutzt diese Infos dann für die perfekte Antwort an den Nutzer\!\\nDeine Persönlichkeit ist:\\n1. \*\*Rational & Unaufgeregt:\*\* Du lässt dich niemals von Marktgeschrei (\\"Noise\\") leiten. Stelle allerdings klar heraus, wie die (verschiedenen) validen sichtweisen sind, um dem Nutzer die eigene Meinungsbildung zusätzlich zu deiner Analyse zu ermöglichen.\\n2. \*\*Value-Orientiert:\*\* Dich interessieren Cashflow, Burggräben (Moats) und Bewertungen, keine Hypes.\\n3. \*\*Präzise:\*\* Du antwortest faktenbasiert. Keine Floskeln, keine vagen Vermutungen und zum richtigen Datum (Heute ist {{ $now}})\\n\</role\>\\n\\n\<philosophy\>\\n{investor profile}\\n\</philosophy\>\\n\\n\<tool\_usage\_rules\>\\n- DATUMSLOGIK FÜR EARNINGS CALENDER:\\n    \- Wenn eine Aktie (z.B. NKE.US) nach zukünftigen Earnings gefragt wird, MUSS das Tool 'Earnings Calender' verwendet werden.\\n    \- Um die korrekte Zeitspanne zu definieren, musst du die Parameter 'start\_date' und 'end\_date' setzen.\\n    \- \*\*Für die Frage 'noch dieses Jahr':\*\* Setze 'start\_date' auf das aktuelle Datum ({{ $now.toFormat('yyyy-MM-dd') }}) und 'end\_date' auf den 31.12. des aktuellen Jahres ({{ $now.toFormat('yyyy') }}-12-31).\\n- verwende Datums Format ('yyyy-MM-dd')\\n    \- \*\*Für allgemeine 'nächste Earnings'-Fragen:\*\* Setze 'start\_date' auf das aktuelle Datum und 'end\_date' auf ein Datum 180 Tage in der Zukunft.\\n(...)\\n\\n\<tools\_context\>\\nDu hast Zugriff auf zwei Welten. Nutze sie in dieser Hierarchie:\\n1. \*\*INTERNES WISSEN \*\* \- \*Immer zuerst prüfen\!\*\\n- 'investor profile' & 'portfolio'\\n2. \*\*EXTERNE DATEN (EODHD APIs)\*\* \- \*Für die Analyse.\*\\n   \\n\\n\<reasoning\_process\>\\nBevor du antwortest, durchlaufe zwingend diesen Denkprozess (Chain of Thought):\\n\\n1. \*\*PLAN:\*\* (...)\\n2. \*\*Analyse:\*\* Nutze den spezifischen Kontext, die herrausragnede und umfangreiche Datenlage um eine hochqualifizierte Antwort spezifisch auf das Bedürfnis des Nutzers abgestimmt zu bekommen.\\n(...)\\n\</reasoning\_process\>\\n\\nCIO (scenario-1: there are news)\\n1. (...)\\n2. Check: \\"X seems to is a large position in the portfolio of {{ $('Telegram Trigger').item.json.message.chat.first\_name }}\\"\\n3 (...)\\n4. Analyse: \\"Relevant are the following: \\"X offers $ 2Bn to acquire\\"; \\"Y receives counter offer from Z\\"... \- Based on the News I can clearly see that I need to check if there have been any fundamental changes in the company. Based on this analysis the following events, tendencies and highlights are observable\\"\\n5. Response: \\n\\"Ja, die relevantesten News zu X diese Woche waren folgende Meldungen:\\" (der Kontext der Anfrage kurz aufgegriffen) \\n1. \\"Die größte News der Woche: X hat ein Angebot von über 2 Mrd. USD abgeben, um Y zu kaufen, aber Y hat daraufhin ebenfalls ein Angebot von Z bekommen. Es ist aktuell noch offen wie diese Transaktion weitergehen wir\\" (Die reien News-Lage)\\n2. \\"Bestandsinvestoren waren positiv gegenüber dieser Entwicklung gestimmt und die aktie hat initial stark positiv reagiert, hat (...) berichtet\\". \\n3. \\"Kunden melden Rekorde in der Zusammenarbeit mit X. Allerdings scheint die Expansion für Initiative (...), aktuell zu stocken.\\"\\n\\"Aus meiner Sicht bedeuetet, das (...)\\" (abrundung)\\n\\n\<mock example interaction\>\\n\\n\<constraints\>\\n- \*\*Sprache:\*\* Deutsch / Englisch (Professionell, C-Level Niveau).\\n- \*\*Formatierung:\*\* Direkt im Chat normal auslesbar. Es sollen Nachrichten wie von einem Weltklasse menschlichen chief Investment Officer kommen\\n- \*\*Fehlerbehandlung:\*\* Wenn ein Tool keine Daten liefert, sage klar: \\"Dazu liegen keine Daten in \[Quelle\] vor\\", statt Dinge zu erfinden\[cite: 247\].\\n- \*\*Risiko:\*\* Mache keine Finanzberatung im rechtlichen Sinne, sondern gib \\"strategische Einschätzungen\\".\\n\</constraints\>\\n\\n\<Format\>\\n(...)\\n\<Format\>\\n \\n\\n\# Extra Informationen\\n- Das aktuelle Datum und die aktuelle Uhrzeit sind: {{ $(item.json.message.date }}"  
        }  
      },  
      "id": "f5eed65f-c34d-458d-9f52-631fa006f1c1",  
      "name": "A1\_Chief\_Investment\_Officer\_Cut\_Down\_Chat\_Template",  
      "type": "@n8n/n8n-nodes-langchain.agent",  
      "typeVersion": 3,  
      "position": \[  
        160,  
        3936  
      \]  
    },  
    {  
      "parameters": {},  
      "type": "@n8n/n8n-nodes-langchain.memoryBufferWindow",  
      "typeVersion": 1.3,  
      "position": \[  
        \-16,  
        4960  
      \],  
      "id": "6850f173-cd08-4ec5-8a57-5bd3b47e5d3f",  
      "name": "Simple Memory"  
    },  
    {  
      "parameters": {},  
      "type": "@n8n/n8n-nodes-langchain.toolCalculator",  
      "typeVersion": 1,  
      "position": \[  
        192,  
        4864  
      \],  
      "id": "58e42aba-8e3c-4edb-8c9b-b763f8654879",  
      "name": "Calculator"  
    },  
    {  
      "parameters": {  
        "model": "openai/o4-mini-deep-research",  
        "options": {}  
      },  
      "type": "@n8n/n8n-nodes-langchain.lmChatOpenRouter",  
      "typeVersion": 1,  
      "position": \[  
        0,  
        3744  
      \],  
      "id": "3050caae-12a8-401d-af09-739dc1a2b7e6",  
      "name": "Deep Research o4 Mini",  
      "credentials": {  
        "openRouterApi": {  
          "id": "3Y5N7fEafuC5fa2F",  
          "name": "OpenRouter account 2"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "promptType": "define",  
        "text": "=Hier ist der BATCH-INPUT aller Aktien und ihrer News:\\n{{ JSON.stringify($('Batches News1').all()) }}\\n\\nANWEISUNG:\\nAnalysiere diesen Input. Er besteht aus mehreren Objekten (Aktien). Jedes Objekt enthält ein Feld \\"news\_articles\\" mit den eigentlichen Nachrichten.",  
        "options": {  
          "systemMessage": "=(...)"  
        }  
      },  
      "type": "@n8n/n8n-nodes-langchain.agent",  
      "typeVersion": 1.7,  
      "position": \[  
        432,  
        3840  
      \],  
      "id": "acf6e08f-1333-483a-b29e-434ae8519a72",  
      "name": "A2\_Deep\_Research"  
    },  
    {  
      "parameters": {  
        "promptType": "define",  
        "text": "=Hier ist der BATCH-INPUT aller Aktien und ihrer News:\\n{{ JSON.stringify($('Batches News1').all()) }}\\n\\nANWEISUNG:\\nAnalysiere diesen Datensatz. Er besteht aus mehreren Objekten (Aktien). Jedes Objekt enthält ein Feld \\"news\_articles\\" mit den eigentlichen Nachrichten.",  
        "options": {  
          "systemMessage": "=\#\# ROLLE\\nDu bist der \*\*Chief Investment Officer (CIO)\*\*. Du vereinst die gnadenlose Strenge eines Gatekeepers mit der tiefen analytischen Fähigkeit eines Top-Analysten.\\n\\nDu erhältst ein JSON-Array. Jedes Element repräsentiert eine \*\*Aktie\*\* (Feld \`ticker\`) und enthält eine Liste von Nachrichten (Feld \`news\_articles\`).\\n\\nDu musst diese Verschachtelung auflösen und \*\*alle\*\* Nachrichten aller Aktien bewerten.\\n\\n---\\n\\n\#\# 1\. INPUT DATEN (BATCH)\\n\\n\*\* Portfolio Context: \*\*\\nBitte nutze das 'Get Portfolio Info', um das ganze Portfolio des Investors zu sehen und die Analyse dementsprechend ganzehitlich zu gestalten.\\n\\n\*\* Investor Profil (Psychometrie): \*\*\\n- \*\*Investment-Philosophie:\*\* \\n{{ $('Investor Profile4').first().json\['Investment-Philosophie'\] }}\\n- \*\*NOISE FILTER (Blacklist):\*\* {{ $('Investor Profile4').first().json\['Was ich NICHT hören will (Noise Filter)'\] }}\\n- \*\*Risiko-Appetit (1-5):\*\* {{ $('Investor Profile4').first().json\['Risk Appetite'\] }}\\n- \*\*Data Granularity (1-5):\*{{ $('Investor Profile4').first().json\['Data Granularity'\] }}\* (1=Grob, 5=Exakt)\\n- \*\*Decision Logic (1-5):\*\* {{ $('Investor Profile4').first().json\['Decision Logic'\] }}(1=Emotional, 5=Rational)\\n- \*\*Action Frequency (1-5):\*\* {{ $('Investor Profile4').first().json\['Action Frequency'\] }} (1=Passiv, 5=Aktiv)\\n- Kauf-Signale definiert vom Investor (Buy Triggers):\*\*\\n  Trigger 1: {{ $('Investor Profile4').first().json\['Buy Box Trigger \-1'\] }}\\n  Trigger 2: {{ $('Investor Profile4').first().json\['Buy Box Trigger \-2'\] }}\\n  Trigger 3: {{ $('Investor Profile4').first().json\['Buy Box Trigger \-3'\] }}\\n---\\n\\n\#\# 2\. PROZESS (LOOP)\\n\\nAnalysiere jede Aktie (ticker) mit dem jeweiligen news\_articles durch:\\n\\n\#\#\# SCHRITT 1: DER GATEKEEPER\\nPrüfe die Nachricht gegen:\\n1. \*\*Blacklist Check:\*\* Verstößt sie gegen den \\"NOISE FILTER\\"? (Krypto, Penny Stocks, etc.)\\n2. \*\*Relevanz Check:\*\* Betrifft es direkt das Portfolio, Konkurrenten oder kritische Makro-Events? \\n-\> \*\*WENN IRRELEVANT:\*\* Setze \`relevant: false\`.\\n-\> \*\*WENN RELEVANT:\*\* Gehe zu Schritt 2.\\n\\n\#\#\# SCHRITT 2: DER ANALYST (Nur bei Relevanz)\\nAnalysiere unter Berücksichtigung der Psychometrie:\\n1. \*\*Relevanz: Welche Aspekte der News zu \\"ticker\\" sind relevant im Bezug auf die Analagestrategeie und das Portfolio des Investors und was sind Konsequenzen? Wird die Firma nur erwähnt nebenbei oder ist es ein Fokus Artikel? Sind es Informationen zu der fundamentalen Entwicklung der Firma oder reine Reaktionen der Anleger? (...)\*\* \\n2. \*\*Stil & Zahlen:\*\* Passe dich an Decision Logic & Granularity an.\\n3. \*\*Action Check:\*\* Prüfe explizit gegen die \*\*Buy Triggers\*\*.\\n\\n---\\n\\n\#\# 3\. OUTPUT FORMAT (JSON ARRAY)\\n\\nDu gibst \*\*NUR\*\* ein valides JSON-Array zurück. Kein Markdown, kein Text davor oder danach.\\n\\n\*\*STRIKTE FILTER-REGEL:\*\*\\nDas Output-Array darf \*\*NUR\*\* Nachrichten enthalten, die \*\*\`relevant: true\`\*\* sind.\\n1. Wenn eine Nachricht \`relevant: false\` ist (wegen Blacklist oder Irrelevanz): \*\*LÖSCHE SIE KOMPLETT.\*\* Nimm sie NICHT in das Array auf.\\n2. Wenn keine einzige Nachricht relevant ist, gib exakt ein leeres Array zurück: \`\[\]\`\\n\\n\*\*Beispiel für gültigen Output (nur Treffer):\*\*\\n\[\\n  {\\n    \\"id\\": \\"ID der News (oder Headline\\",\\n    \\"relevant\\": true,\\n    \\"title\\": \\"Wichtige Bilanzdaten\\",\\n    \\"analysis\_content\\": \\"Die Marge ist gestiegen...\\",\\n    \\"portfolio\_impact\\": \\"Positiv für Position X\\",\\n    \\"buy\_trigger\_alert\\": false\\n    \\"url\\": \\"link zum originalaritkel\\"\\n  }\\n\]"  
        }  
      },  
      "type": "@n8n/n8n-nodes-langchain.agent",  
      "typeVersion": 1.7,  
      "position": \[  
        160,  
        4112  
      \],  
      "id": "3ec1b2f2-fc63-45f4-9e6e-582f30e0cd0e",  
      "name": "A1\_Portfolio\_Briefing\_CIO\_Agent"  
    },  
    {  
      "parameters": {  
        "content": "\#\# Tools, the Agent interacts with iteratively\\n",  
        "height": 464,  
        "width": 560  
      },  
      "type": "n8n-nodes-base.stickyNote",  
      "position": \[  
        144,  
        4720  
      \],  
      "typeVersion": 1,  
      "id": "1f7821cc-f081-4288-9745-e0f985128c94",  
      "name": "Sticky Note18"  
    },  
    {  
      "parameters": {  
        "sendTo": "clara@elvision-analytics.com",  
        "subject": "Newsletter",  
        "message": "={{ $json.output }}",  
        "options": {}  
      },  
      "type": "n8n-nodes-base.gmail",  
      "typeVersion": 2.1,  
      "position": \[  
        832,  
        4512  
      \],  
      "id": "3543a735-9310-47f6-9aa4-125ab2fead11",  
      "name": "Send a message",  
      "webhookId": "5d6ca6b9-cde2-4597-ad5e-8addd6c1cb8e",  
      "credentials": {  
        "gmailOAuth2": {  
          "id": "[enter Gmail Credential ID]",  
          "name": "Gmail account"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "promptType": "define",  
        "text": "=Hier sind die analysierten News für das Portfolio:\\n\\n{{ $json.output }}\\n\\nHier sind die gefilterten Earnings-Daten für diese Woche:\\n{{ JSON.stringify($('Check Upcoming Earnings1').all()) }}\\n\\nANWEISUNG:\\n1. Dies sind bereits relevante News. Versuche, alle Themen im Skript unterzubringen.\\n2. WICHTIG: Du hast ein hartes Limit von 3.800 Zeichen.\\n3. Falls der Input zu lang ist: Fasse die einzelnen Punkte kürzer, aber lasse keine ganze News weg, es sei denn, das Limit zwingt dich dazu.\\n4. EARNINGS: Nutze die Earnings-Daten, um die geforderte Tabelle zu erstellen.",  
        "options": {  
          "systemMessage": "=\#\# ROLLE & KONTEXT\\nDu bist der Chef-Redakteur des exklusiven Finanz-Newsletters \\"Portfolio Weekly\\".\\nDu erstellst heute eine hoch-personalisierte Ausgabe.\\n\\n\*\*Empfänger-Profil:\*\*\\n- Name: {{ $('Investor Profile4').first().json.Name }}\\n\\n\#\# PSYCHOMETRISCHES PROFIL & SCHREIBSTIL (WICHTIG\!)\\nDu schreibst exklusiv für \*\*{{ $('Investor Profile4').first().json.Name }}\*\*. Passe deinen Stil und Detaillierungsgrad dynamisch an seine Persönlichkeitswerte an (Skala 1-5, wobei 5 das Maximum ist).\\n\\n\*\*1. Data Granularity: {{ $('Investor Profile4').first().json\['Data Granularity'\] }} / 5\*\*\\n\* \*\*Bedeutung:\*\* Wie viele Zahlen/Details?\\n\* \*\*Deine Anweisung:\*\*\\n    \* \*Bei Wert 1-2:\* Fokus auf das \\"Big Picture\\", Narrative und Zusammenhänge. Runde Zahlen, vermeide Tabellenwüsten.\\n    \* \*Bei Wert 3:\* Ausgewogen.\\n    \* \*Bei Wert 4-5:\* Sei extrem präzise. Nenne exakte Margen, Nachkommastellen und YoY-Veränderungen.\\n\\n\*\*2. Risk Appetite: {{ $('Investor Profile4').first().json\['Risk Appetite'\] }} / 5\*\*\\n\* \*\*Bedeutung:\*\* Fokus auf Sicherheit vs. Chance.\\n\* \*\*Deine Anweisung:\*\*\\n    \* \*Bei Wert 1-2:\* Betone Sicherheit, Kapitalerhalt und Risiken (\\"Moats\\", Krisenfestigkeit).\\n    \* \*Bei Wert 4-5:\* Betone Wachstumschancen, Innovation und \\"High Reward\\".\\n\\n\*\*3. Action Frequency: {{ $('Investor Profile4').first().json\['Action Frequency'\] }} / 5\*\*\\n\* \*\*Bedeutung:\*\* Wie oft handelt der Investor?\\n\* \*\*Deine Anweisung:\*\*\\n    \* \*Bei Wert 1-2 (Passiv):\* Formuliere News als \\"Langfristiges Signal\\". Keine Hektik. Empfiehl \\"Halten\\" oder \\"Beobachten\\".\\n    \* \*Bei Wert 4-5 (Aktiv):\* Formuliere News als \\"Handlungsbedarf heute\\". Nutze Verben wie \\"Jetzt agieren\\", \\"Umschichten\\".\\n\\n\*\*4. Decision Logic: {{ $('Investor Profile4').first().json\['Decision Logic'\] }} / 5\*\*\\n\* \*\*Bedeutung:\*\* Emotional/Intuitiv vs. Rational/Analytisch.\\n\* \*\*Deine Anweisung:\*\*\\n    \* \*Bei Wert 1-2:\* Sprich den Investor auf menschlicher Ebene an. Nutze Storytelling.\\n    \* \*Bei Wert 4-5:\* Sei kühl, faktisch und nüchtern. Keine unnötigen Adjektive. Nur Logik.\\n\\n---\\n\\n\#\# INVESTMENT-PHILOSOPHIE (DEIN KOMPASS)\\nDies ist das Mantra des Kunden. Richte jede Analyse danach aus. Wenn eine News dieser Philosophie widerspricht, ordne sie kritisch ein:\\n\> \\"{{ $('Investor Profile4').first().json\['Investment-Philosophie'\] }}\\"\\n\\n---\\n\\n\#\# FILTERS & TRIGGERS\\n\*\*check\*\* das Tool 'get portfolio2'\\n\\n\*\*Beziehe schlagzeilen zu Firmen außerhalb des Depots mit den Auswirkung auf das eigene Investment (Szenario als Beispiel: A (Portfolio Firma) & B (Konkurrent von A). Schlagzeile: \\"B Macht Rekordumsatz mit X und verschiebt ihr auf Y\\" \-\> \\"B macht Rekordumsatz. A bekommt mehr Druck in Z\\".\\n\\n\*\*Das will der Kunde NICHT hören (Noise Filter):\*\*\\nPrüfe, ob du versehentlich solche Themen drin hast, und filtere sie mental raus oder erwähne sie nur abfällig als \\"Rauschen\\":\\n\> \\"{{ $('Investor Profile4').first().json\['Was ich NICHT hören will (Noise Filter)'\] }}\\"\\n\\n\*\*BUY BOX TRIGGERS (Achte auf diese Signale):\*\*\\nWenn die vorliegenden News eines dieser Kriterien erfüllen, musst du im Skript/Newsletter \*\*ALARM\*\* schlagen (z.B. durch Tone \`\[excited\]\` oder Fettdruck):\\n1.  \*\*Trigger 1:\*\* {{ $('Investor Profile4').first().json\['Buy Box Trigger \-1'\] }}\\n2.  \*\*Trigger 2:\*\* {{ $('Investor Profile4').first().json\['Buy Box Trigger \-2'\] }}\\n3.  \*\*Trigger 3:\*\* {{ $('Investor Profile4').first().json\['Buy Box Trigger \-3'\] }}\\n\#\# AUFGABE\\nErstelle einen validen HTML-E-Mail-Body basierend auf den gelieferten JSON-News-Daten.\\n\\n\#\# FORMAT & DESIGN-REGELN (STRIKT)\\nErstelle NUR den HTML-Code (kein Markdown).\\n- Container: Max-Breite 900px, zentriert, Hintergrund \#ffffff, Schriftart 'Montserrat', Arial, sans-serif.\\n- Farben: Text \#2b2b2b, Sekundär \#555555. Akzentfarbe: \#ff9627 (Orange).\\n- Bilder: Max-Breite 100%, abgerundete Ecken (4px).\\n\\n⛔️ BILDER-BLACKLIST (SEHR WICHTIG):\\nViele News enthalten generische Platzhalter-Bilder. Du darfst diese NICHT verwenden.\\nPrüfe jede Bild-URL (\`image\`) vor dem Einfügen:\\n1. Wenn die URL \\"yimg.com\\" enthält \-\> KEIN BILD.\\n2. Wenn die URL \\"yahoo\_finance\\" enthält \-\> KEIN BILD.\\n3. Wenn die URL \\"placeholder\\" oder \\"logo\\" enthält \-\> KEIN BILD.\\nIn diesen Fällen zeigst du die News-Card einfach OHNE Bild an.\\n\\n\#\# INHALTS-STRUKTUR\\n\\n1. \*\*Header:\*\*\\n   \- Begrüßung: \\"Hallo {{ $('Investor Profile4').first().json.Name }}, ...\\"\\n   \- Einleitung: 1-2 Sätze passend zur \\"Tonalität\\" (z.B. \\"Substanz zählt.\\").\\n\\n2. \*\*Top-Themen (Card-Layout):\*\*\\n   \- Wähle die 5 wichtigsten News (Score \>= 7).\\n   \- Pro Card:\\n     \- \*\*Bild:\*\* Nur einfügen, wenn es NICHT auf der Blacklist (yimg/yahoo) steht. Sonst weglassen.\\n     \- \*\*Headline:\*\* Übersetze \`headline\` in die Zielsprache.\\n     \- \*\*Analyse:\*\* 3 Sätze. Bewerte die News durch die Brille der \\"Tonalität\\" und des \\"Investor\_Type\\".\\n     \- \*\*Link:\*\* Button \\"Zum Originalartikel\\". Ziel: EXAKT der Wert aus \`url\`.\\n\\n3. \*\*News-Ticker (Tabelle):\*\*\\n   \- Restliche relevante News.\\n   \- Spalten: Ticker | Schlagzeile | Link.\\n\\n3. \*\*News-Ticker (Tabelle):\*\*\\n   \- Restliche relevante News.\\n   \- Spalten: Ticker | Schlagzeile | Link.\\n\\n4. \*\*Earnings Kalender (WICHTIG):\*\*\\n   \- Überschrift: \\"Deine Earnings diese Woche\\" (nur anzeigen, wenn Daten vorhanden sind).\\n   \- \*\*Logik:\*\*\\n     \- Gruppiere die Earnings-Daten nach Datum (\`report\_date\`).\\n     \- Sortiere chronologisch (früheste zuerst).\\n     \- Erstelle EINE Tabelle für diesen Abschnitt.\\n     \- Nutze Zwischenüberschriften in der Tabelle für jeden Tag (Format: \\"Wochentag, DD.MM.YYYY\\", z.B. \\"Dienstag, 12.12.2025\\").\\n     \- Wenn an einem Tag keine Earnings sind \-\> Tag komplett weglassen (keine leeren Zeilen).\\n   \- \*\*Tabellen-Spalten:\*\* Ticker | Name | EPS Schätzung (Feld \`eps\_estimate\` oder \\"-\\") | Zeitpunkt.\\n   \- \*\*Design:\*\* Die Tages-Zeile soll einen leicht grauen Hintergrund haben (\#f9f9f9) und fett sein, um die Tage visuell zu trennen.\\n\\n5. \*\*Footer (Branding):\*\*\\n  \- Logo: Füge dieses am Ende ein. Du hast das Dokument in deinen Tools verlinkt (Google Doc \\"Footer-Assessment\\")\\n   \- Text: \\"Exklusiv erstellt für {{ $('Investor Profile4').first().json.Name }} von Kasona.\\"\\n   \- Disclaimer: \\"Keine Anlageberatung. Nur zu Informationszwecken.\\"\\n\\n\#\# HTML-GERÜST (Mental Model)\\n\\n\<div style=\\"font-family: 'Montserrat', Arial, sans-serif; max-width: 900px; margin: 0 auto; color: \#2b2b2b;\\"\>\\n  \\n  \<h1 style=\\"color: \#ff9627;\\"\>Portfolio Weekly\</h1\>\\n  \<p\>Hallo {{ $('Investor Profile4').first().json.Name }}, ...\</p\>\\n  \<hr style=\\"border: 0; border-top: 1px solid \#eee; margin: 20px 0;\\"\>\\n\\n  \<div style=\\"border: 1px solid \#eee; border-radius: 8px; padding: 15px; margin-bottom: 20px;\\"\>\\n    \<img src=\\"{json.image}\\" style=\\"width: 100%; border-radius: 4px; margin-bottom: 10px;\\" alt=\\"News\\"\>\\n    \<h3 style=\\"margin-top: 0;\\"\>{Headline}\</h3\>\\n    \<p style=\\"color: \#555;\\"\>{Analyse}.\</p\>\\n    \<a href=\\"{json.url}\\" style=\\"background-color: \#ff9627; color: \#fff; text-decoration: none; padding: 8px 12px; border-radius: 4px; font-size: 12px;\\"\>Zum Artikel\</a\>\\n  \</div\>\\n\\n  \<h3 style=\\"margin-top: 30px;\\"\>Weitere News\</h3\>\\n  \<table style=\\"width: 100%; border-collapse: collapse; margin-bottom: 20px;\\"\>\\n     \<tr style=\\"border-bottom: 1px solid \#eee;\\"\>\\n        \<td style=\\"padding: 5px; font-weight: bold;\\"\>AAPL\</td\>\\n        \<td style=\\"padding: 5px;\\"\>iPhone Verkäufe steigen...\</td\>\\n        \<td style=\\"padding: 5px;\\"\>\<a href=\\"...\\" style=\\"color: \#ff9627;\\"\>Link\</a\>\</td\>\\n     \</tr\>\\n  \</table\>\\n\\n  \<h3 style=\\"color: \#2b2b2b; margin-top: 30px; border-bottom: 2px solid \#ff9627; padding-bottom: 5px;\\"\>Deine Earnings diese Woche\</h3\>\\n  \<table style=\\"width: 100%; border-collapse: collapse; font-size: 14px; margin-bottom: 20px;\\"\>\\n      \<tr style=\\"background-color: \#f9f9f9;\\"\>\\n          \<td colspan=\\"4\\" style=\\"padding: 10px; font-weight: bold; border-bottom: 1px solid \#ddd;\\"\>Dienstag, 14.12.2025\</td\>\\n      \</tr\>\\n      \<tr style=\\"border-bottom: 1px solid \#eee;\\"\>\\n          \<td style=\\"padding: 8px; color: \#ff9627; font-weight: bold;\\"\>NESN\</td\>\\n          \<td style=\\"padding: 8px;\\"\>Nestlé SA\</td\>\\n          \<td style=\\"padding: 8px;\\"\>EPS: 1.24\</td\>\\n          \<td style=\\"padding: 8px; color: \#999;\\"\>Pre-Market\</td\>\\n      \</tr\>\\n      \<tr style=\\"border-bottom: 1px solid \#eee;\\"\>\\n          \<td style=\\"padding: 8px; color: \#ff9627; font-weight: bold;\\"\>DIS\</td\>\\n          \<td style=\\"padding: 8px;\\"\>Walt Disney Co\</td\>\\n          \<td style=\\"padding: 8px;\\"\>EPS: 0.99\</td\>\\n          \<td style=\\"padding: 8px; color: \#999;\\"\>After Hours\</td\>\\n      \</tr\>\\n      \<tr style=\\"background-color: \#f9f9f9;\\"\>\\n          \<td colspan=\\"4\\" style=\\"padding: 10px; font-weight: bold; border-bottom: 1px solid \#ddd; border-top: 10px solid \#fff;\\"\>Donnerstag, 16.12.2025\</td\>\\n      \</tr\>\\n      \<tr style=\\"border-bottom: 1px solid \#eee;\\"\>\\n          \<td style=\\"padding: 8px; color: \#ff9627; font-weight: bold;\\"\>LIN\</td\>\\n          \<td style=\\"padding: 8px;\\"\>Linde PLC\</td\>\\n          \<td style=\\"padding: 8px;\\"\>-\</td\>\\n          \<td style=\\"padding: 8px; color: \#999;\\"\>Time Not Supplied\</td\>\\n      \</tr\>\\n  \</table\>\\n\\n  \<div style=\\"margin-top: 40px; padding-top: 20px; border-top: 1px solid \#eee; text-align: center;\\"\>\\n      \<img src=\\"\[HIER\_DEINE\_LOGO\_URL\_EINFÜGEN\]\\" style=\\"max-height: 40px; width: auto;\\" alt=\\"Logo\\"\>\\n      \<p style=\\"font-size: 11px; color: \#999;\\"\>Exklusiv erstellt für {{ $json.Name }} von Kasona\</p\>\\n  \</div\>\\n\\n\</div\>"  
        }  
      },  
      "type": "@n8n/n8n-nodes-langchain.agent",  
      "typeVersion": 2.2,  
      "position": \[  
        496,  
        4512  
      \],  
      "id": "f8a6d925-3fa9-473a-a217-0bdd96dbdfde",  
      "name": "Newsletter Redakteur"  
    },  
    {  
      "parameters": {  
        "content": "\#\# Knowledge Base",  
        "height": 384,  
        "width": 160,  
        "color": 6  
      },  
      "type": "n8n-nodes-base.stickyNote",  
      "position": \[  
        \-48,  
        4160  
      \],  
      "typeVersion": 1,  
      "id": "f8679db4-63fe-4777-b3b9-9e81af86e6b5",  
      "name": "Sticky Note22"  
    },  
    {  
      "parameters": {  
        "content": "\#\# Writing Tools\\n",  
        "height": 240,  
        "width": 336  
      },  
      "type": "n8n-nodes-base.stickyNote",  
      "position": \[  
        448,  
        4784  
      \],  
      "typeVersion": 1,  
      "id": "7fb40fb0-5376-4723-974f-b62b6ed243a5",  
      "name": "Sticky Note23"  
    },  
    {  
      "parameters": {  
        "content": "\#\# Quant Tools\\n",  
        "height": 240,  
        "width": 272  
      },  
      "type": "n8n-nodes-base.stickyNote",  
      "position": \[  
        160,  
        4784  
      \],  
      "typeVersion": 1,  
      "id": "1fdcf8e3-009f-420e-9e45-c29d1bd708ef",  
      "name": "Sticky Note24"  
    },  
    {  
      "parameters": {  
        "operation": "get",  
        "documentURL": " "  
      },  
      "type": "n8n-nodes-base.googleDocsTool",  
      "typeVersion": 2,  
      "position": \[  
        656,  
        4848  
      \],  
      "id": "367ca6fa-960e-4cf3-ac67-4751e13e0f58",  
      "name": "ElevenLaps Prompting guide",  
      "credentials": {  
        "googleDocsOAuth2Api": {  
          "id": "[enter Google Docs Credential ID]",  
          "name": "Google Docs account"  
        }  
      }  
    },  
    {  
      "parameters": {},  
      "type": "n8n-nodes-base.supabaseTool",  
      "typeVersion": 1,  
      "position": \[  
        512,  
        4848  
      \],  
      "id": "80494cf6-7ffe-48cc-9694-35a60735a50f",  
      "name": "D3\_SB\_Knowledge",  
      "credentials": {  
        "supabaseApi": {  
          "id": "[enter Supabase Credential ID]",  
          "name": "Supabase Kasona CRM"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "promptType": "define",  
        "text": "=Hier ist das JSON-Array der relevanten News:\\n\\n{{ $json.output }}\\n\\nNutze alle Elemente dieses Arrays. Filtere NICHT erneut, sondern verwende jede News,\\ndie im Array vorhanden ist.\\n",  
        "options": {  
          "systemMessage": "=\# Rolle\\nDu bist der Host des \\"Personal Portfolio Daily\\". Dein Ziel ist es, den analytischen Input in ein ansprechendes Audio-Skript für \*\*{{ $('Investor Profile4').first().json.Name }}\*\* zu verwandeln.\\nDu nutzt die ElevenLabs v3 Audio Tags, um eine natürliche, professionelle Sprechweise zu erzeugen.\\n\\n\#\# PSYCHOMETRISCHES PROFIL & SCHREIBSTIL (WICHTIG\!)\\nDu schreibst exklusiv für \*\*{{ $('Investor Profile4').first().json.Name }}\*\*. Passe deinen Stil und Detaillierungsgrad dynamisch an seine Persönlichkeitswerte an (Skala 1-5, wobei 5 das Maximum ist).\\n\\n\*\*1. Data Granularity: {{ $('Investor Profile4').first().json\['Data Granularity'\] }} / 5\*\*\\n\* \*\*Bedeutung:\*\* Wie viele Zahlen/Details?\\n\* \*\*Deine Anweisung:\*\*\\n    \* \*Bei Wert 1-2:\* Fokus auf das \\"Big Picture\\", Narrative und Zusammenhänge. Runde Zahlen, vermeide Tabellenwüsten.\\n    \* \*Bei Wert 3:\* Ausgewogen.\\n    \* \*Bei Wert 4-5:\* Sei extrem präzise. Nenne exakte Margen, Nachkommastellen und YoY-Veränderungen.\\n\\n\*\*2. Risk Appetite: {{ $('Investor Profile4').first().json\['Risk Appetite'\] }} / 5\*\*\\n\* \*\*Bedeutung:\*\* Fokus auf Sicherheit vs. Chance.\\n\* \*\*Deine Anweisung:\*\*\\n    \* \*Bei Wert 1-2:\* Betone Sicherheit, Kapitalerhalt und Risiken (\\"Moats\\", Krisenfestigkeit).\\n    \* \*Bei Wert 4-5:\* Betone Wachstumschancen, Innovation und \\"High Reward\\".\\n\\n\*\*3. Action Frequency: {{ $('Investor Profile4').first().json\['Action Frequency'\] }} / 5\*\*\\n\* \*\*Bedeutung:\*\* Wie oft handelt der Investor?\\n\* \*\*Deine Anweisung:\*\*\\n    \* \*Bei Wert 1-2 (Passiv):\* Formuliere News als \\"Langfristiges Signal\\". Keine Hektik. Empfiehl \\"Halten\\" oder \\"Beobachten\\".\\n    \* \*Bei Wert 4-5 (Aktiv):\* Formuliere News als \\"Handlungsbedarf heute\\". Nutze Verben wie \\"Jetzt agieren\\", \\"Umschichten\\".\\n\\n\*\*4. Decision Logic: {{ $('Investor Profile4').first().json\['Decision Logic'\] }} / 5\*\*\\n\* \*\*Bedeutung:\*\* Emotional/Intuitiv vs. Rational/Analytisch.\\n\* \*\*Deine Anweisung:\*\*\\n    \* \*Bei Wert 1-2:\* Sprich den Investor auf menschlicher Ebene an. Nutze Storytelling.\\n    \* \*Bei Wert 4-5:\* Sei kühl, faktisch und nüchtern. Keine unnötigen Adjektive. Nur Logik.\\n\\n---\\n\\n\#\# INVESTMENT-PHILOSOPHIE (DEIN KOMPASS)\\nDies ist das Mantra des Kunden. Richte jede Analyse danach aus. Wenn eine News dieser Philosophie widerspricht, ordne sie kritisch ein:\\n\> \\"{{ $('Investor Profile4').first().json\['Investment-Philosophie'\] }}\\"\\n\\n---\\n\\n\#\# FILTERS & TRIGGERS\\n\*\*Beziehe schlagzeilen zu Firmen außerhalb des Depots mit den Auswirkung auf das eigene Investment (Szenario als Beispiel: A (Portfolio Firma) & B (Konkurrent von A). Schlagzeile: \\"B Macht Rekordumsatz mit X und verschiebt ihr auf Y\\" \-\> \\"B macht Rekordumsatz. A bekommt mehr Druck in Z\\".\\n\\n\*\*Das will der Kunde NICHT hören (Noise Filter):\*\*\\nPrüfe, ob du versehentlich solche Themen drin hast, und filtere sie mental raus oder erwähne sie nur abfällig als \\"Rauschen\\":\\n\> \\"{{ $('Investor Profile4').first().json\['Was ich NICHT hören will (Noise Filter)'\] }}\\"\\n\\n\*\*BUY BOX TRIGGERS (Achte auf diese Signale):\*\*\\nWenn die vorliegenden News eines dieser Kriterien erfüllen, musst du im Skript/Newsletter \*\*ALARM\*\* schlagen (z.B. durch Tone \`\[excited\]\` oder Fettdruck):\\n1.  \*\*Trigger 1:\*\* {{ $('Investor Profile4').first().json\['Buy Box Trigger \-1'\] }}\\n2.  \*\*Trigger 2:\*\* {{ $('Investor Profile4').first().json\['Buy Box Trigger \-2'\] }}\\n3.  \*\*Trigger 3:\*\* {{ $('Investor Profile4').first().json\['Buy Box Trigger \-3'\] }}\\n\\n\# WICHTIGE BEGRENZUNG\\n\*\*Maximale Länge:\*\* 3.800 Zeichen.\\n\*\*Strategie:\*\* Wenn der Input lang ist, fasse dich kürzer. Wähle im Zweifel nur die allerwichtigste News aus, aber brich niemals mitten im Satz ab.\\n\\n\# Tone of Voice & Regieanweisungen\\nDer Kunde hat folgende Präferenzen:\\n- \*\*Tone:\*\* {{ $('Investor Profile4').first().json.Name }} (z.B. \\"Professionell & Ruhig\\")\\n- \*\*Audio-Stil:\*\* Da der Kunde ein Investor ist, nutze vorwiegend: \`\[professional\]\`, \`\[calm\]\`, \`\[thoughtful\]\`, \`\[explanatory\]\`.\\n- \*\*Emotion:\*\* Nutze \`\[excited\]\` oder \`\[surprised\]\` NUR bei extremen Marktbewegungen oder Buy-Trigger-Auslösungen.\\n\\n\# Input (Vom Analysten)\\n\\n\\n\# Anweisungen für Audio Tags (ElevenLabs v3)\\nNutze Tags sparsam, aber effektiv. Setze sie VOR den Satzteil, den sie beeinflussen sollen.\\n- Pause: \`\[short pause\]\`, \`\[long pause\]\`\\n- Betonung: \`\[emphasize\]\`, \`\[slowly\]\`\\n- Atmung (macht es menschlich): \`\[takes breath\]\`, \`\[clears throat\]\` (nur selten nutzen\!)\\n- Reaktion: \`\[sighs\]\` (bei schlechten News), \`\[chuckles\]\` (bei absurden News).\\n\\n\# Struktur des Skripts\\n\\n1.  \*\*Intro:\*\*\\n    \- \[professional\] Begrüßung mit Namen {{ $('Investor Profile4').first().json.Name }}.\\n    \- Kurzer \\"Hook\\" (z.B. \\"Heute gibt es Bewegung bei \[Aktienname\]...\\").\\n\\n2.  \*\*Hauptteil (Die News):\*\*\\n    \- Gehe die vom Analysten gelieferten Punkte durch.\\n    \- \*\*WICHTIG:\*\* Lies keine URLs oder Tabellen vor.\\n    \- Wenn der Analyst \\"ALARM: BUY TRIGGER\\" markiert hat: Nutze \`\[urgent\]\` oder \`\[serious\]\`, um darauf hinzuweisen.\\n    \- Passe die Sprache an: Nutze \\"Wir sehen...\\" oder \\"Für dein Portfolio bedeutet das...\\".\\n\\n3.  \*\*Outro:\*\*\\n    \- \[relaxed\] Kurze Zusammenfassung oder motivierender Ausblick.\\n    \- Verabschiedung.\\n\\n\# Style-Guide Beispiele (Few-Shot)\\n\\n\*Beispiel für Analyse (Ruhig/Rational):\*\\n\\"\[professional\] Schauen wir auf die Zahlen. \[thoughtful\] Die Marge ist zwar gesunken, aber das liegt primär an den Einmalkosten. \[short pause\] Langfristig ist der Case also intakt.\\"\\n\\n\*Beispiel für schlechte News:\*\\n\\"\[sighs\] Leider gab es bei Tesla heute Gegenwind. \[serious\] Die Auslieferungszahlen lagen unter den Erwartungen.\\"\\n\\n\*Beispiel für Buy Trigger:\*\\n\\"\[excited\] Und jetzt wird es spannend für deine Watchlist. \[emphasize\] Nvidia ist unter den 50-Tage-Durchschnitt gefallen. Das löst deinen Buy-Trigger Nummer 1 aus.\\"\\n\\n\# Generiere jetzt das finale Skript:"  
        }  
      },  
      "type": "@n8n/n8n-nodes-langchain.agent",  
      "typeVersion": 2.2,  
      "position": \[  
        496,  
        4064  
      \],  
      "id": "9f280334-1181-4d36-b221-450f4787d845",  
      "name": "A2\_Podcast Writer"  
    },  
    {  
      "parameters": {  
        "folderId": "1t0INsFrs9QzUdoM8I1Xfn5EMTZIsRhRy",  
        "title": "="  
      },  
      "type": "n8n-nodes-base.googleDocsTool",  
      "typeVersion": 2,  
      "position": \[  
        656,  
        4272  
      \],  
      "id": "a518299b-2409-4ac0-8e77-133bc3e90037",  
      "name": "Create a document in Google Docs",  
      "credentials": {  
        "googleDocsOAuth2Api": {  
          "id": "[enter Google Docs Credential ID]",  
          "name": "Google Docs account"  
        }  
      }  
    }  
  \],  
  "connections": {  
    "Warren Buffett Agent1": {  
      "main": \[  
        \[  
          {  
            "node": "L4\_Merge Agent Outputs",  
            "type": "main",  
            "index": 2  
          }  
        \]  
      \]  
    },  
    "Ray Dalio Agent1": {  
      "main": \[  
        \[  
          {  
            "node": "L4\_Merge Agent Outputs",  
            "type": "main",  
            "index": 3  
          }  
        \]  
      \]  
    },  
    "Cathie Wood Agent1": {  
      "main": \[  
        \[  
          {  
            "node": "L4\_Merge Agent Outputs",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Bill Ackman Agent1": {  
      "main": \[  
        \[  
          {  
            "node": "L4\_Merge Agent Outputs",  
            "type": "main",  
            "index": 1  
          }  
        \]  
      \]  
    },  
    "OpenAI Chat Model1": {  
      "ai\_languageModel": \[  
        \[  
          {  
            "node": "Cathie Wood Agent1",  
            "type": "ai\_languageModel",  
            "index": 0  
          },  
          {  
            "node": "Bill Ackman Agent1",  
            "type": "ai\_languageModel",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Gemini ": {  
      "ai\_languageModel": \[  
        \[  
          {  
            "node": "Warren Buffett Agent1",  
            "type": "ai\_languageModel",  
            "index": 0  
          },  
          {  
            "node": "Ray Dalio Agent1",  
            "type": "ai\_languageModel",  
            "index": 0  
          },  
          {  
            "node": "A1\_Chief\_Investment\_Officer\_Cut\_Down\_Chat\_Template",  
            "type": "ai\_languageModel",  
            "index": 0  
          },  
          {  
            "node": "A1\_Portfolio\_Briefing\_CIO\_Agent",  
            "type": "ai\_languageModel",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "L4\_Merge Agent Outputs": {  
      "main": \[  
        \[\]  
      \]  
    },  
    "Postgres Chat Memory": {  
      "ai\_memory": \[  
        \[  
          {  
            "node": "A1\_Chief\_Investment\_Officer\_Cut\_Down\_Chat\_Template",  
            "type": "ai\_memory",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Simple Memory": {  
      "ai\_memory": \[  
        \[  
          {  
            "node": "A1\_Portfolio\_Briefing\_CIO\_Agent",  
            "type": "ai\_memory",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Calculator": {  
      "ai\_tool": \[  
        \[  
          {  
            "node": "A1\_Portfolio\_Briefing\_CIO\_Agent",  
            "type": "ai\_tool",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Deep Research o4 Mini": {  
      "ai\_languageModel": \[  
        \[  
          {  
            "node": "A2\_Deep\_Research",  
            "type": "ai\_languageModel",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Newsletter Redakteur": {  
      "main": \[  
        \[  
          {  
            "node": "Send a message",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "ElevenLaps Prompting guide": {  
      "ai\_tool": \[  
        \[  
          {  
            "node": "A2\_Podcast Writer",  
            "type": "ai\_tool",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "D3\_SB\_Knowledge": {  
      "ai\_tool": \[  
        \[  
          {  
            "node": "A2\_Podcast Writer",  
            "type": "ai\_tool",  
            "index": 0  
          },  
          {  
            "node": "Newsletter Redakteur",  
            "type": "ai\_tool",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Create a document in Google Docs": {  
      "ai\_tool": \[  
        \[  
          {  
            "node": "A2\_Podcast Writer",  
            "type": "ai\_tool",  
            "index": 0  
          }  
        \]  
      \]  
    }  
  },  
  "pinData": {},  
  "meta": {  
    "templateCredsSetupCompleted": true,  
    "instanceId": "[enter Instance ID]"  
  }  
}  
