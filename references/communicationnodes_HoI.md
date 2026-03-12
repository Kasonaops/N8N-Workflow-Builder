{  
  "nodes": \[  
    {  
      "parameters": {  
        "content": "\#\# Communication\\n\\n",  
        "height": 1056,  
        "width": 496,  
        "color": 5  
      },  
      "type": "n8n-nodes-base.stickyNote",  
      "position": \[  
        1248,  
        2048  
      \],  
      "typeVersion": 1,  
      "id": "10a42e56-8461-4d37-aa1f-8182407be876",  
      "name": "Sticky Note7"  
    },  
    {  
      "parameters": {  
        "updates": \[  
          "message"  
        \],  
        "additionalFields": {}  
      },  
      "id": "cff3e649-2626-47d8-bebd-27e166937517",  
      "name": "Telegram Trigger1",  
      "type": "n8n-nodes-base.telegramTrigger",  
      "typeVersion": 1.2,  
      "position": \[  
        1520,  
        2192  
      \],  
      "webhookId": "44c4bf5b-c7bc-48c3-a20a-52a44726bfed",  
      "credentials": {  
        "telegramApi": {  
          "id": "[enter Telegram Credential ID]",  
          "name": "Telegram account"  
        }  
      },  
      "disabled": true  
    },  
    {  
      "parameters": {  
        "chatId": "={{ $json.telegram\_id }}",  
        "text": "🤖 Welcome to AI Hedge Fund Bot\!\\n\\nGet expert portfolio analysis from 4 legendary investors: Warren Buffett, Ray Dalio, Cathie Wood, and Bill Ackman.\\n\\n📋 Commands:\\n/portfolio AAPL:100,BTC:0.5 \- Save holdings\\n/portfolio \- View current portfolio\\n/analyze \- Get AI analysis\\n/risk \- Risk assessment\\n/help \- Show commands\\n\\nStart by adding your portfolio\!",  
        "additionalFields": {}  
      },  
      "id": "a2c794f7-bd32-4bf1-aa34-c9fbd5e7a0d0",  
      "name": "Send Welcome Message1",  
      "type": "n8n-nodes-base.telegram",  
      "typeVersion": 1.2,  
      "position": \[  
        1520,  
        2544  
      \],  
      "webhookId": "b62c72d6-ef62-490b-8f10-cc4d4d0d186e",  
      "credentials": {  
        "telegramApi": {  
          "id": "[enter Telegram Credential ID]",  
          "name": "Telegram account"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "chatId": "={{ $json.telegram\_id }}",  
        "text": "={{ $json.riskMessage }}",  
        "additionalFields": {}  
      },  
      "id": "53e967cc-485c-470f-bf01-c6d9a2cabe47",  
      "name": "Send Risk Assessment1",  
      "type": "n8n-nodes-base.telegram",  
      "typeVersion": 1.2,  
      "position": \[  
        1344,  
        2272  
      \],  
      "webhookId": "1507e0ff-bc0c-430a-9c87-516dcb60c27b",  
      "credentials": {  
        "telegramApi": {  
          "id": "[enter Telegram Credential ID]",  
          "name": "Telegram account"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "chatId": "={{ $json.telegram\_id }}",  
        "text": "={{ $json.riskMessage }}",  
        "additionalFields": {}  
      },  
      "id": "71b798ee-441f-48bb-b373-01a4eaa6e70e",  
      "name": "Send Risk Assessment2",  
      "type": "n8n-nodes-base.telegram",  
      "typeVersion": 1.2,  
      "position": \[  
        1520,  
        2336  
      \],  
      "webhookId": "1507e0ff-bc0c-430a-9c87-516dcb60c27b",  
      "credentials": {  
        "telegramApi": {  
          "id": "[enter Telegram Credential ID]",  
          "name": "Telegram account"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "chatId": "={{ $json.telegram\_id }}",  
        "text": "📚 AI Hedge Fund Bot \- Commands\\n\\n/start \- Welcome message\\n/portfolio SYMBOL:QTY,... \- Save portfolio\\n  Example: /portfolio AAPL:100,BTC:0.5,GOLD:50\\n/portfolio \- View current holdings\\n/analyze \- Multi-agent AI analysis\\n/risk \- Risk metrics & assessment\\n/help \- This message\\n\\n💡 Tips:\\n- Use stock tickers (AAPL, TSLA)\\n- International stocks (TSM, BABA)\\n- Crypto symbols (BTC, ETH, SOL, DOGE)\\n- Commodities (GOLD, OIL, COPPER, WHEAT)",  
        "additionalFields": {}  
      },  
      "id": "44e32365-edee-4640-bfb8-ee8addd50313",  
      "name": "Send Help Message1",  
      "type": "n8n-nodes-base.telegram",  
      "typeVersion": 1.2,  
      "position": \[  
        1344,  
        2464  
      \],  
      "webhookId": "e4300bb0-c28d-4930-a857-89e978c203a4",  
      "credentials": {  
        "telegramApi": {  
          "id": "[enter Telegram Credential ID]",  
          "name": "Telegram account"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "chatId": "={{ $('L4\_Parse Portfolio Input').item.json.telegram\_id }}",  
        "text": "✅ Portfolio saved successfully\!\\n\\nUse /portfolio to view your holdings\\nUse /analyze for AI analysis",  
        "additionalFields": {}  
      },  
      "id": "ed8c0711-3d4b-4e7b-a0d0-7f88095186ac",  
      "name": "Confirm Portfolio Saved1",  
      "type": "n8n-nodes-base.telegram",  
      "typeVersion": 1.2,  
      "position": \[  
        1344,  
        3040  
      \],  
      "webhookId": "8450b806-8f5a-44fe-8cbe-2eeba6597072",  
      "credentials": {  
        "telegramApi": {  
          "id": "[enter Telegram Credential ID]",  
          "name": "Telegram account"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "chatId": "={{ $('Command Router').item.json.telegram\_id }}",  
        "text": "📊 Your portfolio is empty\!\\n\\nUse /portfolio SYMBOL:QTY to add holdings.\\n\\nExample:\\n/portfolio AAPL:100,BTC:0.5,GOLD:50",  
        "additionalFields": {}  
      },  
      "id": "a9c8ac11-5ac2-4dbf-b8d8-5a1be3a59a92",  
      "name": "Send Empty Portfolio Message1",  
      "type": "n8n-nodes-base.telegram",  
      "typeVersion": 1.2,  
      "position": \[  
        1536,  
        3120  
      \],  
      "webhookId": "0ad575d7-6cab-4e49-85b2-e923cf9096d5",  
      "credentials": {  
        "telegramApi": {  
          "id": "[enter Telegram Credential ID]",  
          "name": "Telegram account"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "chatId": "={{ $json.telegram\_id }}",  
        "text": "={{ $json.message }}",  
        "additionalFields": {}  
      },  
      "id": "84710cd4-1388-4650-8fb4-3fc374311ecf",  
      "name": "Send Analysis to Telegram1",  
      "type": "n8n-nodes-base.telegram",  
      "typeVersion": 1.2,  
      "position": \[  
        1344,  
        2112  
      \],  
      "webhookId": "b8f38362-d575-4b2d-93ad-a2e9f7e988e8",  
      "credentials": {  
        "telegramApi": {  
          "id": "[enter Telegram Credential ID]",  
          "name": "Telegram account"  
        }  
      }  
    }  
  \],  
  "connections": {},  
  "pinData": {},  
  "meta": {  
    "templateCredsSetupCompleted": true,  
    "instanceId": "[enter Instance ID]"  
  }  
}  
