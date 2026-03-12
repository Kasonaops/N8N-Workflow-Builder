{
  "nodes": [
    {
      "parameters": {
        "url": "https://eodhd.com/api/calendar/earnings",
        "sendQuery": true,
        "queryParameters": {
          "parameters": [
            {
              "name": "=api_token",
              "value": "=693a6a2fadf2d9.65898521"
            },
            {
              "name": "=fmt",
              "value": "=json"
            },
            {
              "name": "from",
              "value": "={{ $now.minus({days: 7}).toFormat('yyyy-MM-dd') }}"
            },
            {
              "name": "to",
              "value": "={{ $now.toFormat('yyyy-MM-dd') }}"
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.3,
      "position": [
        80,
        368
      ],
      "id": "a0093916-8b1d-4c6b-b3fd-058b33103e0a",
      "name": "Earnings-Calender1",
      "alwaysOutputData": true,
      "retryOnFail": false
    },
    {
      "parameters": {
        "rule": {
          "interval": [
            {
              "field": "weeks",
              "triggerAtDay": [
                1
              ],
              "triggerAtHour": 8,
              "triggerAtMinute": 5
            }
          ]
        }
      },
      "type": "n8n-nodes-base.scheduleTrigger",
      "typeVersion": 1.3,
      "position": [
        -992,
        272
      ],
      "id": "97de11c3-bc61-463b-b31e-4add76c684f1",
      "name": "Schedule Trigger"
    },
    {
      "parameters": {
        "operation": "getAll",
        "tableId": "investor_profiles",
        "returnAll": true,
        "filters": {
          "conditions": [
            {
              "keyName": "zeitraum",
              "condition": "eq",
              "keyValue": "=wöchentlich"
            }
          ]
        }
      },
      "id": "f9d9a98f-af1e-4c2c-bfa4-7b1860d36f5b",
      "name": "D2_SB_Get_Investor_profile",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        -752,
        272
      ],
      "credentials": {
        "supabaseApi": {
          "id": "PLMHEtbMPqz0wGyk",
          "name": "Supabase Kasona CRM"
        }
      }
    },
    {
      "parameters": {
        "operation": "getAll",
        "tableId": "portfolio",
        "returnAll": true,
        "filters": {
          "conditions": [
            {
              "keyName": "portfolio_id",
              "condition": "eq",
              "keyValue": "={{ $json['Portfolio ID'] }}"
            }
          ]
        }
      },
      "id": "92bd5085-e6c3-4913-be9b-9f2716328d2c",
      "name": "D2_SB_Get_Portfolio",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        -112,
        368
      ],
      "credentials": {
        "supabaseApi": {
          "id": "PLMHEtbMPqz0wGyk",
          "name": "Supabase Kasona CRM"
        }
      }
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "555313e1-07f2-4cdb-895a-bdc085095658",
              "name": "Start_Date",
              "value": "={{ $now.minus({days: 7}).toFormat('yyyy-MM-dd') }}",
              "type": "string"
            },
            {
              "id": "672c4d7c-1f03-4b2e-a675-606a8062a8d3",
              "name": "End_Date",
              "value": "={{ $now.toFormat('yyyy-MM-dd') }}",
              "type": "string"
            },
            {
              "id": "a366895f-5d0b-4dfd-bbac-a740a151aee7",
              "name": "Portfolio ID",
              "value": "={{ $json.portfolio_id }}",
              "type": "string"
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [
        -320,
        368
      ],
      "id": "548eddf9-f662-4da3-9e01-28b3c866fdfe",
      "name": "Customer_ID"
    },
    {
      "parameters": {
        "options": {}
      },
      "type": "n8n-nodes-base.splitInBatches",
      "typeVersion": 3,
      "position": [
        -528,
        272
      ],
      "id": "f50b486b-e500-43aa-adb7-0b61f1f3430a",
      "name": "Loop Over Items"
    },
    {
      "parameters": {
        "jsCode": "const items = $input.all();\n\n// 1. Sicherheits-Check\nif (items.length === 0 || items[0].json.status === \"leer\") {\n  return [{\n    json: {\n      message: `Portfolio ${items[0]?.json?.portfolio_match_id || 'Unbekannt'}:\\nKeine relevanten Earnings.`\n    }\n  }];\n}\n\nconst portfolioId = items[0].json.portfolio_match_id;\n\n// 2. Dopplungen entfernen (Deduplizierung)\n// Wir nutzen ein \"Set\", um jeden Ticker nur einmal zu speichern\nconst uniqueTickers = {};\n\nitems.forEach(item => {\n  const data = item.json;\n  const ticker = data.matched_ticker;\n\n  // Wenn wir den Ticker noch nicht haben, speichern wir ihn\n  if (!uniqueTickers[ticker]) {\n    uniqueTickers[ticker] = data.report_date;\n  }\n});\n\n// 3. Die saubere Liste bauen\nlet outputText = `📂 **Müssen in Audio vorkommen: ${portfolioId}**\\n`;\noutputText += `-----------------------------\\n`;\n\n// Wir gehen durch unsere bereinigte Liste\nfor (const [ticker, date] of Object.entries(uniqueTickers)) {\n  outputText += `• **${ticker}** am ${date}\\n`;\n}\n\nreturn [{\n  json: {\n    portfolio_id: portfolioId,\n    message: outputText\n  }\n}];"
      },
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        480,
        368
      ],
      "id": "693c7511-f908-4917-b025-ae987ffe1604",
      "name": "Code in JavaScript"
    },
    {
      "parameters": {
        "jsCode": "// 1. Portfolio ID & Assets holen\nconst currentPortfolioId = $(\"Customer_ID\").first().json[\"Portfolio ID\"];\nconst portfolioAssets = $(\"D2_SB_Get_Portfolio\").all();\n\n// 2. Ticker-Liste aus DB erstellen\nconst myTickers = portfolioAssets.map(item => {\n  const val = item.json.ticker_eod || item.json.ticker_finnhub || item.json.symbol || \"\";\n  return val.toString().split('.')[0].toUpperCase().trim();\n}).filter(t => t !== \"\");\n\n// 3. API Input abrufen & VERSCHACHTELUNG LÖSEN\nconst rawInput = $input.all();\nlet allEarnings = [];\n\n// HIER WAR DER FEHLER: Wir prüfen, ob die Daten in einem \"earnings\"-Array stecken\nif (rawInput.length > 0 && rawInput[0].json.earnings && Array.isArray(rawInput[0].json.earnings)) {\n  // Wir \"entpacken\" das Array, damit wir über die einzelnen Firmen loopen können\n  // Wir verpacken jedes Earning wieder in ein { json: ... } Objekt, damit es n8n-konform bleibt\n  allEarnings = rawInput[0].json.earnings.map(e => ({ json: e }));\n} else {\n  // Fallback, falls die API doch mal flache Daten liefert\n  allEarnings = rawInput;\n}\n\n// 4. Matching Logik\nlet matches = [];\n\nfor (const earning of allEarnings) {\n  // Jetzt greifen wir auf das echte Earning-Objekt zu\n  const eodVal = earning.json.code || earning.json.Code || earning.json.symbol || \"\";\n  const eodTicker = eodVal.toString().split('.')[0].toUpperCase().trim();\n\n  if (myTickers.includes(eodTicker)) {\n    matches.push({\n      json: {\n        ...earning.json,                 \n        portfolio_match_id: currentPortfolioId,\n        matched_ticker: eodTicker\n      }\n    });\n  }\n}\n\n// 5. Ergebnis\nif (matches.length > 0) {\n  return matches;\n} else {\n  return [{\n    json: {\n      status: \"Keine Übereinstimmung\",\n      info: \"Daten wurden entpackt, aber keine Treffer\",\n      anzahl_gepruefter_earnings: allEarnings.length, // Das sollte jetzt > 0 sein (z.B. 500)\n      gesuchte_ticker: myTickers.join(\", \")\n    }\n  }];\n}"
      },
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        272,
        368
      ],
      "id": "c9f56859-abc9-4dfb-b201-995b54a476da",
      "name": "Upcoming Earnings2",
      "alwaysOutputData": true
    },
    {
      "parameters": {
        "url": "https://eodhd.com/api/calendar/earnings",
        "sendQuery": true,
        "queryParameters": {
          "parameters": [
            {
              "name": "=api_token",
              "value": "=693a6a2fadf2d9.65898521"
            },
            {
              "name": "=fmt",
              "value": "=json"
            },
            {
              "name": "from",
              "value": "={{ $('Customer_ID1').item.json.Start_Date }}"
            },
            {
              "name": "to",
              "value": "={{ $('Customer_ID1').item.json.End_Date }}"
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.3,
      "position": [
        48,
        848
      ],
      "id": "fb977799-b363-489a-8451-e6362e08703b",
      "name": "Earnings-Calender2",
      "alwaysOutputData": true,
      "retryOnFail": false
    },
    {
      "parameters": {
        "rule": {
          "interval": [
            {
              "field": "weeks",
              "triggerAtDay": [
                1
              ],
              "triggerAtHour": 8
            }
          ]
        }
      },
      "type": "n8n-nodes-base.scheduleTrigger",
      "typeVersion": 1.3,
      "position": [
        -1024,
        752
      ],
      "id": "f38a071f-c405-47ea-bb80-05e3ad6c1382",
      "name": "Schedule Trigger1"
    },
    {
      "parameters": {
        "operation": "getAll",
        "tableId": "investor_profiles",
        "returnAll": true,
        "filters": {
          "conditions": [
            {
              "keyName": "zeitraum",
              "condition": "eq",
              "keyValue": "=wöchentlich"
            }
          ]
        }
      },
      "id": "33a5c447-3e0a-49e3-ac58-9312e564f709",
      "name": "D2_SB_Get_Investor_profile1",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        -752,
        752
      ],
      "credentials": {
        "supabaseApi": {
          "id": "PLMHEtbMPqz0wGyk",
          "name": "Supabase Kasona CRM"
        }
      }
    },
    {
      "parameters": {
        "operation": "getAll",
        "tableId": "portfolio",
        "returnAll": true,
        "filters": {
          "conditions": [
            {
              "keyName": "portfolio_id",
              "condition": "eq",
              "keyValue": "={{ $json['Portfolio ID'] }}"
            }
          ]
        }
      },
      "id": "68a7c553-d8a8-4823-8e23-281ed0d956c3",
      "name": "D2_SB_Get_Portfolio1",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        -144,
        848
      ],
      "credentials": {
        "supabaseApi": {
          "id": "PLMHEtbMPqz0wGyk",
          "name": "Supabase Kasona CRM"
        }
      }
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "555313e1-07f2-4cdb-895a-bdc085095658",
              "name": "Start_Date",
              "value": "={{ $now.toFormat('yyyy-MM-dd') }}",
              "type": "string"
            },
            {
              "id": "672c4d7c-1f03-4b2e-a675-606a8062a8d3",
              "name": "End_Date",
              "value": "={{ $now.plus({days: 7}).toFormat('yyyy-MM-dd') }}",
              "type": "string"
            },
            {
              "id": "a366895f-5d0b-4dfd-bbac-a740a151aee7",
              "name": "Portfolio ID",
              "value": "={{ $json.portfolio_id }}",
              "type": "string"
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [
        -352,
        848
      ],
      "id": "1d974982-2bc9-47ad-9dec-a72e68209b29",
      "name": "Customer_ID1"
    },
    {
      "parameters": {
        "options": {}
      },
      "type": "n8n-nodes-base.splitInBatches",
      "typeVersion": 3,
      "position": [
        -560,
        752
      ],
      "id": "79db5bb1-2d9a-49a0-a206-ad47f682926d",
      "name": "Loop Over Items1"
    },
    {
      "parameters": {
        "content": "## Zeitraum heute + 7 tage",
        "height": 448,
        "width": 1936,
        "color": 6
      },
      "type": "n8n-nodes-base.stickyNote",
      "typeVersion": 1,
      "position": [
        -1088,
        656
      ],
      "id": "e28d67f0-ee6c-41ed-b87f-cd1aabecb786",
      "name": "Sticky Note1"
    },
    {
      "parameters": {
        "jsCode": "const items = $input.all();\n\n// 1. Sicherheits-Check\nif (items.length === 0 || items[0].json.status === \"leer\") {\n  return [{\n    json: {\n      message: `Portfolio ${items[0]?.json?.portfolio_match_id || 'Unbekannt'}:\\nKeine relevanten Earnings.`\n    }\n  }];\n}\n\nconst portfolioId = items[0].json.portfolio_match_id;\n\n// 2. Dopplungen entfernen (Deduplizierung)\n// Wir nutzen ein \"Set\", um jeden Ticker nur einmal zu speichern\nconst uniqueTickers = {};\n\nitems.forEach(item => {\n  const data = item.json;\n  const ticker = data.matched_ticker;\n\n  // Wenn wir den Ticker noch nicht haben, speichern wir ihn\n  if (!uniqueTickers[ticker]) {\n    uniqueTickers[ticker] = data.report_date;\n  }\n});\n\n// 3. Die saubere Liste bauen\nlet outputText = `📊 **Anstehende Earnings: ${portfolioId}**\\n`;\noutputText += `-----------------------------\\n`;\n\n// Wir gehen durch unsere bereinigte Liste\nfor (const [ticker, date] of Object.entries(uniqueTickers)) {\n  outputText += `• **${ticker}** am ${date}\\n`;\n}\n\nreturn [{\n  json: {\n    portfolio_id: portfolioId,\n    message: outputText\n  }\n}];"
      },
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        448,
        848
      ],
      "id": "8aef22c1-bf04-4459-b10c-a1741a2ce66b",
      "name": "Code in JavaScript1"
    },
    {
      "parameters": {
        "jsCode": "// 1. Portfolio ID & Assets holen\nconst currentPortfolioId = $(\"Customer_ID1\").first().json[\"Portfolio ID\"];\nconst portfolioAssets = $(\"D2_SB_Get_Portfolio1\").all();\n\n// 2. Ticker-Liste aus DB erstellen\nconst myTickers = portfolioAssets.map(item => {\n  const val = item.json.ticker_eod || item.json.ticker_finnhub || item.json.symbol || \"\";\n  return val.toString().split('.')[0].toUpperCase().trim();\n}).filter(t => t !== \"\");\n\n// 3. API Input abrufen & VERSCHACHTELUNG LÖSEN\nconst rawInput = $input.all();\nlet allEarnings = [];\n\n// HIER WAR DER FEHLER: Wir prüfen, ob die Daten in einem \"earnings\"-Array stecken\nif (rawInput.length > 0 && rawInput[0].json.earnings && Array.isArray(rawInput[0].json.earnings)) {\n  // Wir \"entpacken\" das Array, damit wir über die einzelnen Firmen loopen können\n  // Wir verpacken jedes Earning wieder in ein { json: ... } Objekt, damit es n8n-konform bleibt\n  allEarnings = rawInput[0].json.earnings.map(e => ({ json: e }));\n} else {\n  // Fallback, falls die API doch mal flache Daten liefert\n  allEarnings = rawInput;\n}\n\n// 4. Matching Logik\nlet matches = [];\n\nfor (const earning of allEarnings) {\n  // Jetzt greifen wir auf das echte Earning-Objekt zu\n  const eodVal = earning.json.code || earning.json.Code || earning.json.symbol || \"\";\n  const eodTicker = eodVal.toString().split('.')[0].toUpperCase().trim();\n\n  if (myTickers.includes(eodTicker)) {\n    matches.push({\n      json: {\n        ...earning.json,                 \n        portfolio_match_id: currentPortfolioId,\n        matched_ticker: eodTicker\n      }\n    });\n  }\n}\n\n// 5. Ergebnis\nif (matches.length > 0) {\n  return matches;\n} else {\n  return [{\n    json: {\n      status: \"Keine Übereinstimmung\",\n      info: \"Daten wurden entpackt, aber keine Treffer\",\n      anzahl_gepruefter_earnings: allEarnings.length, // Das sollte jetzt > 0 sein (z.B. 500)\n      gesuchte_ticker: myTickers.join(\", \")\n    }\n  }];\n}"
      },
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        240,
        848
      ],
      "id": "2ce40969-6bb0-4f20-80d0-a2d9c41b289d",
      "name": "Upcoming Earnings3",
      "alwaysOutputData": true
    },
    {
      "parameters": {
        "content": "## Elevenlabs creation with shortend version of the Text \n",
        "height": 272,
        "width": 944,
        "color": 6
      },
      "type": "n8n-nodes-base.stickyNote",
      "typeVersion": 1,
      "position": [
        -1120,
        1184
      ],
      "id": "df4cbd2f-5073-4b2e-beb1-deae5196f81b",
      "name": "Sticky Note2"
    },
    {
      "parameters": {
        "content": "## Zeitraum heute - 7 tage",
        "height": 384,
        "width": 1952,
        "color": 6
      },
      "type": "n8n-nodes-base.stickyNote",
      "typeVersion": 1,
      "position": [
        -1104,
        192
      ],
      "id": "69977535-457f-41ac-b2ec-36a4b9de0c86",
      "name": "Sticky Note"
    },
    {
      "parameters": {},
      "type": "n8n-nodes-base.manualTrigger",
      "typeVersion": 1,
      "position": [
        -1008,
        1280
      ],
      "id": "7a5adabc-2b34-4c2b-aa77-e4ea3bd0ac90",
      "name": "When clicking 'Execute workflow'"
    },
    {
      "parameters": {
        "chatId": "8296201650",
        "text": "={{ $json.message }}",
        "additionalFields": {
          "appendAttribution": false
        }
      },
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [
        688,
        368
      ],
      "id": "a6aa73e0-4a7d-4d97-94b6-5ac59f208626",
      "name": "Send a text message",
      "webhookId": "39d37033-9331-447a-b548-61ad47c8673c",
      "credentials": {
        "telegramApi": {
          "id": "aJ7uocKuTDxp0TTp",
          "name": "Quality Check Earnings"
        }
      }
    },
    {
      "parameters": {
        "chatId": "8296201650",
        "text": "={{ $json.message }}",
        "replyMarkup": "=",
        "forceReply": {},
        "replyKeyboardOptions": {},
        "replyKeyboardRemove": {},
        "additionalFields": {
          "appendAttribution": false
        }
      },
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [
        656,
        848
      ],
      "id": "461f46e2-3847-4234-9793-44217742c632",
      "name": "Send a text message1",
      "webhookId": "39d37033-9331-447a-b548-61ad47c8673c",
      "credentials": {
        "telegramApi": {
          "id": "aJ7uocKuTDxp0TTp",
          "name": "Quality Check Earnings"
        }
      }
    },
    {
      "parameters": {
        "resource": "speech",
        "voice": {
          "__rl": true,
          "value": "Cqbq4nsuUe1we6J45miU",
          "mode": "list",
          "cachedResultName": "Helmut - News & Anchorman"
        },
        "text": "={{ $json.data }}\n\n[warmly] Das war eine Kasona Production. [pause duration=\"0.5s\"] Wir filtern die relevanten Entwicklungen mit unserem Prozess und dem Einsatz von künstlicher Intelligenz heraus. Dies stellt keine Kauf- oder Verkaufsempfehlungen dar. Bis zum nächsten Mal!",
        "additionalOptions": {
          "model": {
            "__rl": true,
            "value": "eleven_v3",
            "mode": "list",
            "cachedResultName": "Eleven v3 (alpha)"
          },
          "outputFormat": "mp3_44100_128",
          "voiceSettings": "{\n  \"stability\": 0.5,\n  \"similarity_boost\": 0.75,\n  \"style\": 0,\n  \"use_speaker_boost\": true,\n  \"speed\": 1\n}"
        },
        "requestOptions": {}
      },
      "type": "@elevenlabs/n8n-nodes-elevenlabs.elevenLabs",
      "typeVersion": 1,
      "position": [
        -608,
        1280
      ],
      "id": "333220e7-598d-4c6c-900d-a0fa60384a7c",
      "name": "Podcast Production",
      "credentials": {
        "elevenLabsApi": {
          "id": "r3xd3GwopHuWPOUv",
          "name": "2.1.1_HOI"
        }
      }
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "de08c139-1e59-4999-8163-e6f0ab5b0c3c",
              "name": "name",
              "value": "Simon Rolfes",
              "type": "string"
            },
            {
              "id": "c9192586-c16e-4e9c-ac80-dcf119f09f2e",
              "name": "earnings",
              "value": "<ul style=\"margin: 0; padding-left: 20px; font-size: 14px; color: #2b2b2b; list-style-type: disc;\">    <li style=\"margin-bottom: 5px;\"><strong>NESN</strong>: 19.02.2026</li>    <li style=\"margin-bottom: 0;\"><strong>WDS</strong>: 23.02.2026</li> </ul>",
              "type": "string"
            },
            {
              "id": "0791808e-e81c-471d-a207-e28ca4809dd9",
              "name": "data",
              "value": "[newscaster] Schlagzeilen: EssilorLuxottica beschleunigt Wachstum durch Smart Eyewear, Cochlear unter Margen- und Marktanteilsdruck, Disney regelt die Nachfolge bei Fokus auf Streaming und Experiences.  [professional] Hallo Simon Rolfes. Willkommen zum Update am 17.02.2026. Das Marktbild ist gemischt: Qualität und Preissetzungsmacht zählen, während Kosten und Wettbewerb schneller durchschlagen.  Deep Dive – Thesis-Check [serious][analytical] Cochlear (CHEOY): Operativer Gegenwind sichtbar. Umsatz -2 % (konstante Währung), Nettogewinn 195 Mio. USD, Bruttomarge sank um 2 Prozentpunkte auf 73 %. Ursachen: Mix-Verschiebung in Emerging Markets und Kosten für das neue „Nexa"-Produkt. Preisdruck beim Nexa-Launch führte zu Marktanteilsverlusten – der Burggraben wird getestet. Positiv: +10 % bei Implantaten in Kernmärkten. Belastend wirkt ein starker AUD (~30 Mio. USD Gewinn-Gegenwind).  [confident][steady] EssilorLuxottica (ESLOF): Die Wachstums-These gewinnt Momentum. 2025 +11 % Umsatz (konstante Währung), Q4 sogar +18 %. Über 7 Mio. verkaufte KI-Brillen signalisieren Skalierung. FCF stieg auf 2,8 Mrd. EUR, operative Marge bei 16 % trotz US-Zöllen und Investitionen. Dividende 4,00 EUR plus Rückkäufe stützen. Strategisch: Die Macht in Retail/Wholesale und Partnerschaften (u. a. Meta) sichern den Innovationsvorsprung.  Colgate-Palmolive (CL): Solide Defensive. Quartalsumsatz +5,8 %, getragen von Mundpflege und Tiernahrung. 63 Jahre Dividendensteigerung. Der Aktienverkauf durch den CEO (45.000 Stück) wirkt wie Portfoliomanagement. Ausblick 2026: 2–6 % Umsatzwachstum und zweistelliges EPS-Wachstum avisiert. Fokus: Wettbewerb im Online-Bereich.  [confident] Merck & Co. (MRK): Die Brücke über die „Patentklippe" trägt. EPS +19 %, Erwartungen geschlagen. Für 2026 wird 1–3 % Wachstum erwartet. Das Management beziffert die Pipeline-Chancen jenseits des Keytruda-Patents (2028) auf über 70 Mrd. USD. Risiken: Tarife und Generika-Druck bei Impfstoffen.  Disney (DIS): Nachfolge geklärt: Bob Iger geht im März 2026, Josh D'Amaro übernimmt (Iger bleibt Berater bis Jahresende). Fundamental: Streaming ist profitabel (~1 Mrd. USD Gewinn; Ziel 10 % Marge), Experiences (Parks/Kreuzfahrten) erzielen Rekordumsätze über 10 Mrd. USD. Risiken: KI-Rechtsstreitigkeiten und mögliche Abspaltungen.  Zoetis (ZTS.US): Resilientes Wachstum normalisiert sich. Umsatz 2,39 Mrd. USD (+3 %). Druck bei Schmerzprodukten (Librela/Solensia), Stärke bei Parasitenmitteln. Ausblick 2026: 3–5 % organisches Umsatz- und 3–6 % Gewinnwachstum. Die These langlebiger Tiergesundheits-Nachfrage bleibt intakt.  Standard-Updates (Thesis-Signale) Nestlé (NESN.SW): Lieferengpässe bei Säuglingsnahrung nach Rückruf kosten kurzfristig Marge; 24/7-Produktion läuft zur Vertrauenssicherung.  Roche (ROG.SW): Starke Phase-III-Daten für Gazyva stärken das Innovations-Narrativ.  BP (BP.LSE): Bilanziell angespannt. Gewinn 2025: 7,5 Mrd. USD (-16 %), Rückkäufe pausiert, Schulden 22 Mrd. USD. Strategie-Pivot zurück zu Öl/Gas.  Linde (LIN.US): Bestätigt Qualitätsprofil (15 % EPS-Wachstum p.a. über 5 Jahre).  McCormick (MKC.US): Defensiv, aber Margendruck durch Inflation und Tarife.  Schindler (SCHN.SW): Operative Erholung (12,6 % EBIT-Marge, 1,5 Mrd. CHF FCF). Modernisierungs-Orders +19 %, China bleibt schwierig (-10 %).  Otis (OTIS.US): Fokus auf Service-Verträge bei schwachen Neuanlagen; hohe Verschuldung und China-Zyklus im Blick.  [professional] Fazit: Die Portfolio-Gesundheit ist solide. Starke „Compounder"-Signale (EssilorLuxottica, Merck, Roche, Linde) stehen einer operativen Watchlist (Cochlear, BP) gegenüber. Konsum-Werte (Colgate, McCormick) bleiben robust. Bis zum nächsten Briefing.",
              "type": "string"
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [
        -800,
        1280
      ],
      "id": "83dd9acb-f048-4737-bdf3-2b10f5fe5a1b",
      "name": "Edit Fields2"
    },
    {
      "parameters": {
        "sendTo": "hallo@kasona.ai",
        "subject": "=KASONA Podcast - Portfolio Briefing",
        "message": "=<html><head><meta charset=\"utf-8\"></head><body>\n<div style=\"font-family: 'Montserrat', Helvetica, Arial, sans-serif; max-width: 900px; margin: 0 auto; background-color: #ffffff; color: #2b2b2b; line-height: 1.6; border: 1px solid #f0f0f0;\">\n\n  <div style=\"padding: 40px 40px 10px 40px; text-align: center;\">\n    <img src=\"https://i.ibb.co/SXm16CZB/Kasona-Notion-Hintergrund.png\" style=\"max-width: 250px; height: auto; margin-bottom: 20px;\" alt=\"Kasona Logo\">\n    \n    <div style=\"width: 40px; height: 1px; background-color: #ff9627; margin: 0 auto;\"></div>\n\n    <div style=\"margin-top: 25px; margin-bottom: 10px;\">\n      <span style=\"font-size: 11px; color: #666; text-transform: uppercase; letter-spacing: 1.5px; background-color: #f9f9f9; padding: 8px 18px; border-radius: 50px; border: 1px solid #eeeeee; display: inline-block;\">\n        Analysierter Zeitraum: {{ $now.minus({days: 7}).toFormat('dd.MM.yyyy') }} – {{ $now.toFormat('dd.MM.yyyy') }}\n      </span>\n    </div>\n  </div>\n\n  <div style=\"padding: 20px 60px 40px 60px;\">\n    <p style=\"font-size: 16px; margin-bottom: 25px;\">\n      Guten Tag <strong>{{ $('Edit Fields2').item.json.name }}</strong>,\n    </p>\n\n    <p style=\"margin-bottom: 20px;\">\n      Anbei erhalten Sie Ihr personalisiertes Audio-Briefing für die aktuelle Kalenderwoche. \n    </p>\n\n    <p style=\"margin-bottom: 30px; color: #2b2b2b;\">\n      Die entsprechende Audio-Datei (MP3) finden Sie direkt im Anhang dieser E-Mail\n    </p>\n<div style=\"margin: 30px 0; padding: 20px; background-color: #fdfdfd; border-left: 4px solid #ff9627; border-radius: 4px;\">\n  <p style=\"font-size: 14px; font-weight: bold; margin-top: 0; color: #2b2b2b; text-transform: uppercase;\">\n    Anstehende Earnings (Ihre Auswahl):\n  </p>{{ $('Edit Fields2').item.json.earnings }}\n</div>\n    <p style=\"margin-top: 40px;\">\n      Beste Grüße,<br>\n      <strong>Ihr Kasona Team</strong>\n    </p>\n  </div>\n\n\n  <div style=\"padding: 0 60px; text-align: center;\">\n    <p style=\"font-size: 10px; color: #bbb; line-height: 1.4; margin: 0; max-width: 600px; margin: 0 auto;\">\n      <strong>Wichtiger Hinweis:</strong> Diese Audio-Analyse dient ausschließlich Informationszwecken für den Empfänger. Sie stellt keine Anlageberatung, Steuerberatung oder Rechtsberatung dar. Die Inhalte sind nicht als Aufforderung zum Kauf oder Verkauf von Wertpapieren zu verstehen.\n    </p>\n  </div>\n\n  <table role=\"presentation\" width=\"100%\" cellspacing=\"0\" cellpadding=\"0\" border=\"0\" style=\"margin-top:40px; background-color: #f9f9f9; border-top: 1px solid #eee;\">\n    <tr>\n      <td align=\"center\" style=\"font-family: Arial, sans-serif; color: #555555; font-size: 12px; padding: 40px 0;\">\n\n        <div style=\"margin-bottom:15px; font-size:12px; line-height:18px;\">\n          <strong style=\"font-size:13px; color:#2b2b2b;\">Kasona Plattform</strong><br>\n          <a href=\"https://stan.store/kasona/p/kasonaplatform\" target=\"_blank\" style=\"color:#ff9627; text-decoration:none;\">Registrieren</a> \n          &nbsp;•&nbsp; \n          <a href=\"https://community.stan.store/kasona/home\" target=\"_blank\" style=\"color:#ff9627; text-decoration:none;\">Einloggen</a>\n        </div>\n\n        <table role=\"presentation\" cellspacing=\"0\" cellpadding=\"10\" border=\"0\" align=\"center\">\n          <tr>\n            <td align=\"center\">\n              <a href=\"https://www.kasona.ai/\" target=\"_blank\" style=\"text-decoration:none;\">\n                <span style=\"font-size:20px; color:#2b2b2b;\">🌐</span>\n              </a>\n            </td>\n            <td align=\"center\">\n              <a href=\"https://www.linkedin.com/in/julian-elsaesser/\" target=\"_blank\" style=\"text-decoration:none;\">\n                <span style=\"font-size:20px; color:#2b2b2b;\">🔗</span>\n              </a>\n            </td>\n            <td align=\"center\">\n              <a href=\"https://www.youtube.com/@julianelsaesser\" target=\"_blank\" style=\"text-decoration:none;\">\n                <span style=\"font-size:20px; color:#2b2b2b;\">▶️</span>\n              </a>\n            </td>\n          </tr>\n        </table>\n\n        <div style=\"margin-top:10px; font-size:12px; line-height:18px; color:#555555;\">\n          <strong>Geschäftsführer Julian Elsässer • Kasona</strong><br>\n          <a href=\"https://www.kasona.ai/\" target=\"_blank\" style=\"color:#ff9627; text-decoration:none;\">Kasona Website</a><br>\n          <a href=\"https://www.linkedin.com/in/julian-elsaesser/\" target=\"_blank\" style=\"color:#ff9627; text-decoration:none;\">LinkedIn Profil</a><br>\n          <a href=\"https://www.youtube.com/@julianelsaesser\" target=\"_blank\" style=\"color:#ff9627; text-decoration:none;\">YouTube Kanal</a>\n          <br><br>\n          © Kasona / Elvision Analytics GmbH\n        </div>\n\n        <p style=\"font-size: 11px; color: #999; margin-top: 20px;\">\n          Exklusiv erstellt für {{ $('Edit Fields2').item.json.name }}\n        </p>\n\n      </td>\n    </tr>\n  </table>\n</div>\n</body></html>",
        "options": {
          "appendAttribution": false,
          "attachmentsUi": {
            "attachmentsBinary": [
              {}
            ]
          }
        }
      },
      "type": "n8n-nodes-base.gmail",
      "typeVersion": 2.1,
      "position": [
        -400,
        1280
      ],
      "id": "c3ec6ed4-b1f4-4e49-a66f-71e0e1277ab4",
      "name": "Mail Podcast",
      "webhookId": "620b6bf0-3959-4dcc-8679-17683e217a22",
      "credentials": {
        "gmailOAuth2": {
          "id": "eIhuYFf3V59QPoCA",
          "name": "Gmail account"
        }
      }
    }
  ],
  "connections": {
    "Earnings-Calender1": {
      "main": [
        [
          {
            "node": "Upcoming Earnings2",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Schedule Trigger": {
      "main": [
        [
          {
            "node": "D2_SB_Get_Investor_profile",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "D2_SB_Get_Investor_profile": {
      "main": [
        [
          {
            "node": "Loop Over Items",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "D2_SB_Get_Portfolio": {
      "main": [
        [
          {
            "node": "Earnings-Calender1",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Customer_ID": {
      "main": [
        [
          {
            "node": "D2_SB_Get_Portfolio",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Loop Over Items": {
      "main": [
        [],
        [
          {
            "node": "Customer_ID",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Code in JavaScript": {
      "main": [
        [
          {
            "node": "Send a text message",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Upcoming Earnings2": {
      "main": [
        [
          {
            "node": "Code in JavaScript",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Earnings-Calender2": {
      "main": [
        [
          {
            "node": "Upcoming Earnings3",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Schedule Trigger1": {
      "main": [
        [
          {
            "node": "D2_SB_Get_Investor_profile1",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "D2_SB_Get_Investor_profile1": {
      "main": [
        [
          {
            "node": "Loop Over Items1",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "D2_SB_Get_Portfolio1": {
      "main": [
        [
          {
            "node": "Earnings-Calender2",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Customer_ID1": {
      "main": [
        [
          {
            "node": "D2_SB_Get_Portfolio1",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Loop Over Items1": {
      "main": [
        [],
        [
          {
            "node": "Customer_ID1",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Code in JavaScript1": {
      "main": [
        [
          {
            "node": "Send a text message1",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Upcoming Earnings3": {
      "main": [
        [
          {
            "node": "Code in JavaScript1",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "When clicking 'Execute workflow'": {
      "main": [
        [
          {
            "node": "Edit Fields2",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Send a text message": {
      "main": [
        [
          {
            "node": "Loop Over Items",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Send a text message1": {
      "main": [
        [
          {
            "node": "Loop Over Items1",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Podcast Production": {
      "main": [
        [
          {
            "node": "Mail Podcast",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Edit Fields2": {
      "main": [
        [
          {
            "node": "Podcast Production",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "pinData": {},
  "meta": {
    "templateCredsSetupCompleted": true,
    "instanceId": "2cd9fbe14fa83efd12e2d5f5cf656f5130d068a628bd4f61c1dcf1f3b8fffd69"
  }
}
