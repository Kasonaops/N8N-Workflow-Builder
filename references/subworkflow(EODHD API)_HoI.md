  
{  
  "nodes": \[  
    {  
      "parameters": {  
        "content": "\#\# Subworkflow EOD API",  
        "height": 496,  
        "width": 1472,  
        "color": 4  
      },  
      "type": "n8n-nodes-base.stickyNote",  
      "typeVersion": 1,  
      "position": \[  
        \-816,  
        5280  
      \],  
      "id": "1401121b-cef7-4203-83a0-37907fcf0cf2",  
      "name": "Sticky Note30"  
    },  
    {  
      "parameters": {  
        "workflowInputs": {  
          "values": \[  
            {  
              "name": "company\_name"  
            }  
          \]  
        }  
      },  
      "type": "n8n-nodes-base.executeWorkflowTrigger",  
      "typeVersion": 1.1,  
      "position": \[  
        \-768,  
        5504  
      \],  
      "id": "82dcaf40-b06b-480b-82a7-c8ab3f1b5077",  
      "name": "When Executed by Another Workflow"  
    },  
    {  
      "parameters": {  
        "conditions": {  
          "options": {  
            "caseSensitive": true,  
            "leftValue": "",  
            "typeValidation": "strict",  
            "version": 3  
          },  
          "conditions": \[  
            {  
              "id": "d0e8b95f-51c7-489f-8a7c-47e83576f82a",  
              "leftValue": "={{ $('Formular (Test)').item.json.company\_name }}",  
              "rightValue": "={{ $json.aktienname }}",  
              "operator": {  
                "type": "string",  
                "operation": "equals"  
              }  
            }  
          \],  
          "combinator": "or"  
        },  
        "options": {}  
      },  
      "type": "n8n-nodes-base.if",  
      "typeVersion": 2.3,  
      "position": \[  
        \-320,  
        5440  
      \],  
      "id": "e5ab1934-426c-4a43-a147-94a265fd8c0e",  
      "name": "If"  
    },  
    {  
      "parameters": {  
        "jsCode": "// 1\. Hole alle Suchergebnisse\\nconst results \= items.map(item \=\> item.json);\\n\\n// 2\. Filter: Nur 'Common Stock'\\n// EODHD liefert manchmal 'ETF' oder 'Fund', wir wollen Aktien.\\nconst stocks \= results.filter(item \=\> item.Type \=== 'Common Stock');\\n\\n// 3\. Logik: Finde den besten Ticker\\nlet bestMatch \= null;\\n\\n// PRIO A: US Exchange (Wallstreet hat Prio)\\nconst usMatch \= stocks.find(s \=\> s.Exchange \=== 'US' || s.Code.endsWith('.US'));\\n\\n// PRIO B: Deutsche Börsen (Frankfurt / Xetra) als Fallback für deutsche Firmen\\nconst deMatch \= stocks.find(s \=\> s.Exchange \=== 'F' || s.Exchange \=== 'XETRA' || s.Code.endsWith('.F'));\\n\\n// Entscheidung\\nif (usMatch) {\\n    bestMatch \= usMatch;\\n} else if (deMatch) {\\n    bestMatch \= deMatch;\\n} else if (stocks.length \> 0\) {\\n    // Fallback: Nimm einfach den allerersten Common Stock (z.B. LSE oder PA)\\n    bestMatch \= stocks\[0\];\\n}\\n\\n// 4\. Output Formatierung\\nif (bestMatch) {\\n    // Sicherstellen, dass das Suffix da ist (EODHD Standard)\\n    let ticker \= bestMatch.Code;\\n    const exchange \= bestMatch.Exchange;\\n    \\n    // Wenn Exchange US ist und Ticker kein '.' hat \-\> .US anhängen\\n    if (exchange \=== 'US' && \!ticker.includes('.')) ticker \+= '.US';\\n    // Wenn Exchange F ist \-\> .F anhängen\\n    else if (exchange \=== 'F' && \!ticker.includes('.')) ticker \+= '.F';\\n    // Wenn Exchange nicht im Code ist \-\> Exchange anhängen (Sicherheitsnetz)\\n    else if (\!ticker.includes('.')) ticker \+= \`.${exchange}\`;\\n\\n    return {\\n        json: {\\n            ticker: ticker,\\n            name: bestMatch.Name,\\n            currency: bestMatch.Currency,\\n            found: true\\n        }\\n    };\\n} else {\\n    return {\\n        json: {\\n            found: false,\\n            error: \\"No valid Common Stock found for this name.\\"\\n        }\\n    };\\n}"  
      },  
      "type": "n8n-nodes-base.code",  
      "typeVersion": 2,  
      "position": \[  
        144,  
        5568  
      \],  
      "id": "c5c4abf5-9495-463f-bb82-12ddcf724dae",  
      "name": "Strict Filter Logic"  
    },  
    {  
      "parameters": {  
        "url": "=https://eodhd.com/api/search/{{ $('Formular (Test)').item.json.company\_name }}",  
        "sendQuery": true,  
        "queryParameters": {  
          "parameters": \[  
            {  
              "name": "=api\_token",  
              "value": "=[enter EODHD API Token]"  
            },  
            {  
              "name": "fmt",  
              "value": "=json"  
            },  
            {  
              "name": "exchange",  
              "value": "US"  
            }  
          \]  
        },  
        "options": {}  
      },  
      "type": "n8n-nodes-base.httpRequest",  
      "typeVersion": 4.3,  
      "position": \[  
        \-64,  
        5568  
      \],  
      "id": "b6bcb7e8-b1d0-498d-b5db-4fc90ac6dbb8",  
      "name": "Search API for Stocks, ETFs, Mutual Funds, and Indices1",  
      "alwaysOutputData": true,  
      "retryOnFail": false  
    },  
    {  
      "parameters": {  
        "formTitle": "Ticker Tester",  
        "formDescription": "Gib einen Firmennamen ein (z.B. Linde, Apple)",  
        "formFields": {  
          "values": \[  
            {  
              "fieldLabel": "company\_name"  
            }  
          \]  
        },  
        "options": {}  
      },  
      "type": "n8n-nodes-base.formTrigger",  
      "typeVersion": 2.2,  
      "position": \[  
        \-768,  
        5344  
      \],  
      "id": "52a150c0-bdc0-4fed-8a86-8e107cb689b0",  
      "name": "Formular (Test)",  
      "webhookId": "test-ticker-resolver"  
    },  
    {  
      "parameters": {  
        "url": "https://eodhd.com/api/calendar/earnings",  
        "sendQuery": true,  
        "queryParameters": {  
          "parameters": \[  
            {  
              "name": "=api\_token",  
              "value": "=[enter EODHD API Token]"  
            },  
            {  
              "name": "=fmt",  
              "value": "=json"  
            },  
            {  
              "name": "from",  
              "value": "={{ $now.toFormat('yyyy-MM-dd') }}"  
            },  
            {  
              "name": "to",  
              "value": "={{ $now.plus({days: 7}).toFormat('yyyy-MM-dd') }}"  
            },  
            {  
              "name": "symbols",  
              "value": "={{ $json.Ticker }}"  
            }  
          \]  
        },  
        "options": {}  
      },  
      "type": "n8n-nodes-base.httpRequest",  
      "typeVersion": 4.3,  
      "position": \[  
        368,  
        5568  
      \],  
      "id": "b6cc1fad-aee0-4c89-8395-c4dd34355a01",  
      "name": "Historical & Upcoming Earnings API2",  
      "alwaysOutputData": true,  
      "retryOnFail": false  
    },  
    {  
      "parameters": {  
        "operation": "getAll",  
        "tableId": "portfolio",  
        "returnAll": true,  
        "filters": {  
          "conditions": \[  
            {  
              "keyName": "company\_id",  
              "condition": "eq",  
              "keyValue": "=261001"  
            }  
          \]  
        }  
      },  
      "id": "9ddb86e3-7e74-4278-ae79-3ebfd35a530d",  
      "name": "Get Portfolio from Supabase2",  
      "type": "n8n-nodes-base.supabase",  
      "typeVersion": 1,  
      "position": \[  
        \-544,  
        5440  
      \],  
      "alwaysOutputData": true,  
      "credentials": {  
        "supabaseApi": {  
          "id": "[enter Supabase Credential ID]",  
          "name": "Supabase Kasona CRM"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "url": "https://eodhd.com/api/calendar/earnings",  
        "sendQuery": true,  
        "queryParameters": {  
          "parameters": \[  
            {  
              "name": "=api\_token",  
              "value": "=[enter EODHD API Token]"  
            },  
            {  
              "name": "=fmt",  
              "value": "=json"  
            },  
            {  
              "name": "from",  
              "value": "={{ $now.toFormat('yyyy-MM-dd') }}"  
            },  
            {  
              "name": "to",  
              "value": "={{ $now.plus({days: 7}).toFormat('yyyy-MM-dd') }}"  
            },  
            {  
              "name": "symbols",  
              "value": "={{ $json.Ticker }}"  
            }  
          \]  
        },  
        "options": {}  
      },  
      "type": "n8n-nodes-base.httpRequest",  
      "typeVersion": 4.3,  
      "position": \[  
        \-48,  
        5376  
      \],  
      "id": "ba0bb069-a72d-4982-ad60-cfc785053e10",  
      "name": "Historical & Upcoming Earnings API3",  
      "alwaysOutputData": true,  
      "retryOnFail": false  
    }  
  \],  
  "connections": {  
    "When Executed by Another Workflow": {  
      "main": \[  
        \[  
          {  
            "node": "Get Portfolio from Supabase2",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "If": {  
      "main": \[  
        \[  
          {  
            "node": "Historical & Upcoming Earnings API3",  
            "type": "main",  
            "index": 0  
          }  
        \],  
        \[  
          {  
            "node": "Search API for Stocks, ETFs, Mutual Funds, and Indices1",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Strict Filter Logic": {  
      "main": \[  
        \[  
          {  
            "node": "Historical & Upcoming Earnings API2",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Search API for Stocks, ETFs, Mutual Funds, and Indices1": {  
      "main": \[  
        \[  
          {  
            "node": "Strict Filter Logic",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Formular (Test)": {  
      "main": \[  
        \[  
          {  
            "node": "Get Portfolio from Supabase2",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Get Portfolio from Supabase2": {  
      "main": \[  
        \[  
          {  
            "node": "If",  
            "type": "main",  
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
