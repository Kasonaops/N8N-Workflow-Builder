{  
  "nodes": \[  
    {  
      "parameters": {  
        "url": "https://eodhd.com/api/news",  
        "sendQuery": true,  
        "queryParameters": {  
          "parameters": \[  
            {  
              "name": "=api\_token",  
              "value": "= [enter EODHD API Token]"  
            },  
            {  
              "name": "from",  
              "value": "={{ $now.minus({days: 7}).toFormat('yyyy-MM-dd') }}"  
            },  
            {  
              "name": "to",  
              "value": "={{ $now.toFormat('yyyy-MM-dd') }}"  
            },  
            {  
              "name": "s",  
              "value": "={{ $json.Ticker }}"  
            },  
            {  
              "name": "fmt",  
              "value": "json"  
            }  
          \]  
        },  
        "options": {}  
      },  
      "type": "n8n-nodes-base.httpRequest",  
      "typeVersion": 4.3,  
      "position": \[  
        \-528,  
        4496  
      \],  
      "id": "a4b68b38-4f23-4f0d-87b0-0a7e5972755c",  
      "name": "Financial News API2",  
      "alwaysOutputData": true,  
      "retryOnFail": false  
    },  
    {  
      "parameters": {  
        "url": "https://eodhd.com/api/screener",  
        "sendQuery": true,  
        "queryParameters": {  
          "parameters": \[  
            {  
              "name": "=api\_token",  
              "value": "= [enter EODHD API Token]"  
            },  
            {  
              "name": "sort",  
              "value": "={{ $json.sort }}"  
            },  
            {  
              "name": "signals",  
              "value": "={{ $json.signals }}"  
            },  
            {  
              "name": "filters",  
              "value": "={{ $json.filters }}"  
            }  
          \]  
        },  
        "options": {}  
      },  
      "type": "n8n-nodes-base.httpRequest",  
      "typeVersion": 4.3,  
      "position": \[  
        \-528,  
        4912  
      \],  
      "id": "64d66078-ee92-4162-9a3c-84a05fbc5dd2",  
      "name": "Stock Market Screener(Der \\"Schnäppchen-Jäger\\")",  
      "alwaysOutputData": true,  
      "retryOnFail": false  
    },  
    {  
      "parameters": {  
        "url": "=https://eodhd.com/api/fundamentals/{{ $json.Ticker }}",  
        "sendQuery": true,  
        "queryParameters": {  
          "parameters": \[  
            {  
              "name": "=api\_token",  
              "value": "=[enter EODHD API Token]"  
            },  
            {  
              "name": "filter",  
              "value": "General,Highlights,Valuation,Technicals"  
            }  
          \]  
        },  
        "options": {}  
      },  
      "type": "n8n-nodes-base.httpRequest",  
      "typeVersion": 4.3,  
      "position": \[  
        \-784,  
        4496  
      \],  
      "id": "675cef16-e123-49ee-ba08-c90e9e173c1d",  
      "name": "Fundamental Data",  
      "alwaysOutputData": true,  
      "retryOnFail": false  
    },  
    {  
      "parameters": {  
        "url": "=https://eodhd.com/api/macro-indicator/{{ $json.Country }}",  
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
              "name": "indicator",  
              "value": "={{ $json.Indicator }}"  
            }  
          \]  
        },  
        "options": {}  
      },  
      "type": "n8n-nodes-base.httpRequest",  
      "typeVersion": 4.3,  
      "position": \[  
        \-240,  
        4912  
      \],  
      "id": "e3f9cfae-a7ad-47cf-a72e-b645529758d6",  
      "name": "Macro Indicators API1",  
      "alwaysOutputData": true,  
      "retryOnFail": false  
    },  
    {  
      "parameters": {  
        "url": "https://eodhd.com/api/sentiments",  
        "sendQuery": true,  
        "queryParameters": {  
          "parameters": \[  
            {  
              "name": "=api\_token",  
              "value": "= [enter EODHD API Token]"  
            },  
            {  
              "name": "from",  
              "value": "={{ $now.minus({days: 7}).toFormat('yyyy-MM-dd') }}"  
            },  
            {  
              "name": "to",  
              "value": "={{ $now.toFormat('yyyy-MM-dd') }}"  
            },  
            {  
              "name": "s",  
              "value": "={{ $json.Ticker }}"  
            }  
          \]  
        },  
        "options": {}  
      },  
      "type": "n8n-nodes-base.httpRequest",  
      "typeVersion": 4.3,  
      "position": \[  
        \-528,  
        5104  
      \],  
      "id": "913e7146-b633-4b1d-927e-0c82b3aad008",  
      "name": "Sentiment Data API",  
      "alwaysOutputData": true,  
      "retryOnFail": false  
    },  
    {  
      "parameters": {  
        "url": "=https://eodhd.com/api/historical-market-cap/{{ $json.Ticker }}",  
        "sendQuery": true,  
        "queryParameters": {  
          "parameters": \[  
            {  
              "name": "=api\_token",  
              "value": "= [enter EODHD API Token]"  
            },  
            {  
              "name": "from",  
              "value": "={{ $now.minus({years: 1}).toFormat('yyyy-MM-dd') }}"  
            },  
            {  
              "name": "to",  
              "value": "={{ $now.toFormat('yyyy-MM-dd') }}"  
            }  
          \]  
        },  
        "options": {}  
      },  
      "type": "n8n-nodes-base.httpRequest",  
      "typeVersion": 4.3,  
      "position": \[  
        \-784,  
        4704  
      \],  
      "id": "ce4e95ab-5cf9-471f-921f-81b9289c30d5",  
      "name": "Historical Market Capitalization ",  
      "alwaysOutputData": true,  
      "retryOnFail": false  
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
        \-528,  
        4704  
      \],  
      "id": "c9e89cb9-ac29-4031-91f5-5f1802cb1bdd",  
      "name": "Historical & Upcoming Earnings API1",  
      "alwaysOutputData": true,  
      "retryOnFail": false  
    },  
    {  
      "parameters": {  
        "url": "https://eodhd.com/api/calendar/dividends",  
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
              "name": "filter\[date\_from\]",  
              "value": "={{ $now.toFormat('yyyy-MM-dd') }}"  
            },  
            {  
              "name": "filter\[date\_to\]",  
              "value": "={{ $now.plus({months: 12}).toFormat('yyyy-MM-dd') }}"  
            },  
            {  
              "name": " filter\[symbol\]",  
              "value": "={{ $json.Ticker }}"  
            }  
          \]  
        },  
        "options": {}  
      },  
      "type": "n8n-nodes-base.httpRequest",  
      "typeVersion": 4.3,  
      "position": \[  
        \-240,  
        4704  
      \],  
      "id": "ac859f6a-ea9e-4ae6-acef-357d6e317e6d",  
      "name": "Historical & Upcoming Dividends API",  
      "alwaysOutputData": true,  
      "retryOnFail": false  
    },  
    {  
      "parameters": {  
        "url": "=https://eodhd.com/api/search/ {{ $json\['company name'\] }}",  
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
        \-256,  
        4496  
      \],  
      "id": "98001818-66d7-49fb-aa6d-a5286a40323a",  
      "name": "Search API for Stocks, ETFs, Mutual Funds, and Indices",  
      "alwaysOutputData": true,  
      "retryOnFail": false  
    },  
    {  
      "parameters": {  
        "url": "=https://eodhd.com/api/fundamentals/{{ $json.Crypto }}.CC",  
        "sendQuery": true,  
        "queryParameters": {  
          "parameters": \[  
            {  
              "name": "=api\_token",  
              "value": "=[enter EODHD API Token]"  
            }  
          \]  
        },  
        "options": {}  
      },  
      "type": "n8n-nodes-base.httpRequest",  
      "typeVersion": 4.3,  
      "position": \[  
        \-784,  
        4912  
      \],  
      "id": "f6b1fdce-3c67-40ed-ad71-4663ea7ec154",  
      "name": "Fundamental Data: Cryptocurrencies",  
      "alwaysOutputData": true,  
      "retryOnFail": false  
    },  
    {  
      "parameters": {  
        "content": "\#\# HTTP Nodes Tested by Kasona",  
        "height": 864,  
        "width": 752,  
        "color": 4  
      },  
      "type": "n8n-nodes-base.stickyNote",  
      "typeVersion": 1,  
      "position": \[  
        \-816,  
        4400  
      \],  
      "id": "7faec9d6-5fe9-4d07-9253-0b3bf15bf4c0",  
      "name": "Sticky Note21"  
    },  
    {  
      "parameters": {  
        "url": "=https://eodhd.com/api/macro-indicator/USA",  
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
              "name": "indicator",  
              "value": "inflation\_consumer\_prices\_annual"  
            }  
          \]  
        },  
        "options": {}  
      },  
      "type": "n8n-nodes-base.httpRequest",  
      "typeVersion": 4.3,  
      "position": \[  
        \-208,  
        4976  
      \],  
      "id": "8865ff11-a9f1-495c-9ee8-2dd6888fb012",  
      "name": "Macro Indicators: Inflation (USA)",  
      "alwaysOutputData": true,  
      "retryOnFail": false  
    }  
  \],  
  "connections": {},  
  "pinData": {},  
  "meta": {  
    "templateCredsSetupCompleted": true,  
    "instanceId": "[enter Instance ID]"  
  }  
}  
