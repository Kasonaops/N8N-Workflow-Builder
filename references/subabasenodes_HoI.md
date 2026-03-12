{  
  "nodes": \[  
    {  
      "parameters": {  
        "content": "\#\# The Components \- Saved & Memorized Data Acess \\n1. Supabase (a. (...) & b- vector store (...))\\nWe need company\_id to access records- Where to get company\_id without access to DB. \\nSearch with Company Name\\n",  
        "height": 656,  
        "width": 560,  
        "color": 6  
      },  
      "type": "n8n-nodes-base.stickyNote",  
      "position": \[  
        \-816,  
        2032  
      \],  
      "typeVersion": 1,  
      "id": "0881c2da-2ce0-45c0-9744-61847132b0a8",  
      "name": "Sticky Note1"  
    },  
    {  
      "parameters": {},  
      "type": "@n8n/n8n-nodes-langchain.embeddingsGoogleGemini",  
      "typeVersion": 1,  
      "position": \[  
        \-576,  
        2368  
      \],  
      "id": "5975a888-9c55-48b1-b254-3174ba6a447b",  
      "name": "Embeddings Google Gemini",  
      "credentials": {  
        "googlePalmApi": {  
          "id": "Es6DkzjKvEqkEqN7",  
          "name": "Google Gemini(PaLM) Api account"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "options": {}  
      },  
      "type": "@n8n/n8n-nodes-langchain.documentDefaultDataLoader",  
      "typeVersion": 1.1,  
      "position": \[  
        \-448,  
        2304  
      \],  
      "id": "0a80f337-a903-45a2-8bc1-ba6b32cd0253",  
      "name": "Default Data Loader"  
    },  
    {  
      "parameters": {  
        "mode": "insert",  
        "tableName": {  
          "\_\_rl": true,  
          "value": "portfolio",  
          "mode": "list",  
          "cachedResultName": "portfolio"  
        },  
        "options": {}  
      },  
      "type": "@n8n/n8n-nodes-langchain.vectorStoreSupabase",  
      "typeVersion": 1.3,  
      "position": \[  
        \-544,  
        2192  
      \],  
      "id": "f97f6b40-dff1-4cfb-8f98-a8a2a2c139fd",  
      "name": "D1\_SB\_Knowledge\_Vector\_",  
      "credentials": {  
        "supabaseApi": {  
          "id": "[enter Supabase Credential ID]",  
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
          "conditions": \[  
            {  
              "keyName": "company\_id",  
              "condition": "eq",  
              "keyValue": "=261001"  
            }  
          \]  
        }  
      },  
      "id": "10fed678-6756-4e79-aca2-6654574f30ae",  
      "name": "D2\_SB\_Get\_Portfolio",  
      "type": "n8n-nodes-base.supabase",  
      "typeVersion": 1,  
      "position": \[  
        \-752,  
        2192  
      \],  
      "credentials": {  
        "supabaseApi": {  
          "id": "[enter Supabase Credential ID]",  
          "name": "Supabase Kasona CRM"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "tableId": "portfolio",  
        "fieldsUi": {  
          "fieldValues": \[  
            {  
              "fieldId": "company\_id",  
              "fieldValue": "=261001"  
            },  
            {  
              "fieldId": "ticker"  
            },  
            {  
              "fieldId": "aktienname"  
            },  
            {  
              "fieldId": "bourse"  
            },  
            {  
              "fieldId": "land"  
            },  
            {  
              "fieldId": "kategorie"  
            },  
            {  
              "fieldId": "sektor"  
            },  
            {  
              "fieldId": "kommentar\_besitzer"  
            },  
            {  
              "fieldId": "currency"  
            },  
            {  
              "fieldId": "ticker\_finnhub"  
            },  
            {  
              "fieldId": "ticker\_eod"  
            },  
            {  
              "fieldId": "isin"  
            },  
            {  
              "fieldId": "created\_at"  
            },  
            {  
              "fieldId": "updated\_at"  
            },  
            {  
              "fieldId": "asset\_class"  
            }  
          \]  
        }  
      },  
      "id": "ee58be69-3fa3-4661-ba25-a74274c9f381",  
      "name": "D2\_SB\_Save\_Port",  
      "type": "n8n-nodes-base.supabase",  
      "typeVersion": 1,  
      "position": \[  
        \-784,  
        2368  
      \],  
      "credentials": {  
        "supabaseApi": {  
          "id": "[enter Supabase Credential ID]",  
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
          "conditions": \[  
            {  
              "keyName": "company\_id",  
              "condition": "eq",  
              "keyValue": "=261029"  
            }  
          \]  
        }  
      },  
      "id": "43acac58-ebd3-424b-b145-9a32c9b09089",  
      "name": "Get Portfolio from Supabase1",  
      "type": "n8n-nodes-base.supabase",  
      "typeVersion": 1,  
      "position": \[  
        \-400,  
        2416  
      \],  
      "credentials": {  
        "supabaseApi": {  
          "id": "[enter Supabase Credential ID]",  
          "name": "Supabase Kasona CRM"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "operation": "executeQuery",  
        "query": "SELECT\\n  company\_id,\\n  company\_name\\nFROM companies\\nWHERE company\_name ILIKE '%' || {{$json.company\_name}} || '%'\\nORDER BY company\_name\\nLIMIT 5;",  
        "options": {}  
      },  
      "type": "n8n-nodes-base.postgres",  
      "typeVersion": 2.6,  
      "position": \[  
        \-640,  
        2768  
      \],  
      "id": "1e37d03e-840b-4cb5-8864-d075c83a9f15",  
      "name": "Execute a SQL query",  
      "credentials": {  
        "postgres": {  
          "id": "yd1OHxdNYXPvbSjR",  
          "name": "Postgres account"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "tableId": "companies",  
        "dataToSend": "autoMapInputData"  
      },  
      "type": "n8n-nodes-base.supabase",  
      "typeVersion": 1,  
      "position": \[  
        \-544,  
        2544  
      \],  
      "id": "7665ef03-f93f-40c3-a66d-d3231afc608f",  
      "name": "Create a row",  
      "credentials": {  
        "supabaseApi": {  
          "id": "[enter Supabase Credential ID]",  
          "name": "Supabase Kasona CRM"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "operation": "getAll",  
        "tableId": "investor\_profiles",  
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
      "id": "88b723c4-5ec1-4deb-836c-acdaaafba7bf",  
      "name": "D2\_SB\_Get\_Investor\_Profile",  
      "type": "n8n-nodes-base.supabase",  
      "typeVersion": 1,  
      "position": \[  
        \-752,  
        2544  
      \],  
      "credentials": {  
        "supabaseApi": {  
          "id": "[enter Supabase Credential ID]",  
          "name": "Supabase Kasona CRM"  
        }  
      }  
    }  
  \],  
  "connections": {  
    "Embeddings Google Gemini": {  
      "ai\_embedding": \[  
        \[  
          {  
            "node": "D1\_SB\_Knowledge\_Vector\_",  
            "type": "ai\_embedding",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Default Data Loader": {  
      "ai\_document": \[  
        \[  
          {  
            "node": "D1\_SB\_Knowledge\_Vector\_",  
            "type": "ai\_document",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "D2\_SB\_Save\_Port": {  
      "main": \[  
        \[\]  
      \]  
    },  
    "Get Portfolio from Supabase1": {  
      "main": \[  
        \[\]  
      \]  
    }  
  },  
  "pinData": {},  
  "meta": {  
    "templateCredsSetupCompleted": true,  
    "instanceId": "[enter Instance ID]"  
  }  
}  
