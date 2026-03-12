{  
  "nodes": \[  
    {  
      "parameters": {  
        "updates": \[  
          "message"  
        \],  
        "additionalFields": {}  
      },  
      "id": "95944b0a-b6a7-41dd-9adc-ffb5ce7a2eda",  
      "name": "Telegram Trigger",  
      "type": "n8n-nodes-base.telegramTrigger",  
      "typeVersion": 1.2,  
      "position": \[  
        \-672,  
        768  
      \],  
      "webhookId": "44c4bf5b-c7bc-48c3-a20a-52a44726bfed",  
      "credentials": {  
        "telegramApi": {  
          "id": "[enter Telegram Credential ID]",  
          "name": "Telegram account"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "assignments": {  
          "assignments": \[  
            {  
              "id": "id-1",  
              "name": "command",  
              "value": "={{ $json.message.text.split(' ')\[0\].toLowerCase() }}",  
              "type": "string"  
            },  
            {  
              "id": "id-2",  
              "name": "telegram\_id",  
              "value": "={{ $json.message.chat.id }}",  
              "type": "number"  
            },  
            {  
              "id": "id-3",  
              "name": "username",  
              "value": "={{ $json.message.from.username }}",  
              "type": "string"  
            },  
            {  
              "id": "id-4",  
              "name": "args",  
              "value": "={{ $json.message.text.split(' ').slice(1).join(' ') }}",  
              "type": "string"  
            }  
          \]  
        },  
        "includeOtherFields": true,  
        "options": {}  
      },  
      "id": "a2f2ed9f-8a5e-4981-a7a0-ff28df7e8c78",  
      "name": "Parse Command",  
      "type": "n8n-nodes-base.set",  
      "typeVersion": 3.4,  
      "position": \[  
        \-448,  
        768  
      \]  
    },  
    {  
      "parameters": {  
        "rules": {  
          "values": \[  
            {  
              "conditions": {  
                "options": {  
                  "caseSensitive": true,  
                  "leftValue": "",  
                  "typeValidation": "strict",  
                  "version": 2  
                },  
                "conditions": \[  
                  {  
                    "leftValue": "={{ $json.command }}",  
                    "rightValue": "/start",  
                    "operator": {  
                      "type": "string",  
                      "operation": "equals"  
                    },  
                    "id": "a1b09765-1cee-4277-b7c1-0c9087c27f56"  
                  }  
                \],  
                "combinator": "and"  
              }  
            },  
            {  
              "conditions": {  
                "options": {  
                  "caseSensitive": true,  
                  "leftValue": "",  
                  "typeValidation": "strict",  
                  "version": 2  
                },  
                "conditions": \[  
                  {  
                    "leftValue": "={{ $json.command }}",  
                    "rightValue": "/help",  
                    "operator": {  
                      "type": "string",  
                      "operation": "equals"  
                    },  
                    "id": "1a18b719-1b87-488a-b213-37b1fb88ca58"  
                  }  
                \],  
                "combinator": "and"  
              }  
            },  
            {  
              "conditions": {  
                "options": {  
                  "caseSensitive": true,  
                  "leftValue": "",  
                  "typeValidation": "strict",  
                  "version": 2  
                },  
                "conditions": \[  
                  {  
                    "leftValue": "={{ $json.command }}",  
                    "rightValue": "/portfolio",  
                    "operator": {  
                      "type": "string",  
                      "operation": "equals"  
                    },  
                    "id": "ce8f46ff-9e54-401b-b41a-6f9cc15d75cb"  
                  },  
                  {  
                    "leftValue": "={{ $json.args }}",  
                    "rightValue": "",  
                    "operator": {  
                      "type": "string",  
                      "operation": "notEquals"  
                    },  
                    "id": "b39326a6-783e-42a8-a011-74900e3715e5"  
                  }  
                \],  
                "combinator": "and"  
              }  
            },  
            {  
              "conditions": {  
                "options": {  
                  "caseSensitive": true,  
                  "leftValue": "",  
                  "typeValidation": "strict",  
                  "version": 2  
                },  
                "conditions": \[  
                  {  
                    "leftValue": "={{ $json.command }}",  
                    "rightValue": "/portfolio",  
                    "operator": {  
                      "type": "string",  
                      "operation": "equals"  
                    },  
                    "id": "535e2650-5afd-4abf-b83a-3bd82779f002"  
                  },  
                  {  
                    "leftValue": "={{ $json.args }}",  
                    "rightValue": "",  
                    "operator": {  
                      "type": "string",  
                      "operation": "equals"  
                    },  
                    "id": "0d4234c2-b528-43e9-bf8d-7030ca7a34da"  
                  }  
                \],  
                "combinator": "and"  
              }  
            },  
            {  
              "conditions": {  
                "options": {  
                  "caseSensitive": true,  
                  "leftValue": "",  
                  "typeValidation": "strict",  
                  "version": 2  
                },  
                "conditions": \[  
                  {  
                    "leftValue": "={{ $json.command }}",  
                    "rightValue": "/analyze",  
                    "operator": {  
                      "type": "string",  
                      "operation": "equals"  
                    },  
                    "id": "1b9d60a3-e389-489c-8565-765d0c55f2de"  
                  }  
                \],  
                "combinator": "and"  
              }  
            },  
            {  
              "conditions": {  
                "options": {  
                  "caseSensitive": true,  
                  "leftValue": "",  
                  "typeValidation": "strict",  
                  "version": 2  
                },  
                "conditions": \[  
                  {  
                    "leftValue": "={{ $json.command }}",  
                    "rightValue": "/risk",  
                    "operator": {  
                      "type": "string",  
                      "operation": "equals"  
                    },  
                    "id": "641b8b72-b4b2-46ec-b2f3-ca6ca9bb5595"  
                  }  
                \],  
                "combinator": "and"  
              }  
            }  
          \]  
        },  
        "options": {}  
      },  
      "id": "1a42c5b3-0337-4c5b-9e7c-0fbacccef4f6",  
      "name": "Command Router",  
      "type": "n8n-nodes-base.switch",  
      "typeVersion": 3.3,  
      "position": \[  
        \-224,  
        704  
      \]  
    },  
    {  
      "parameters": {  
        "chatId": "={{ $json.telegram\_id }}",  
        "text": "🤖 Welcome to AI Hedge Fund Bot\!\\n\\nGet expert portfolio analysis from 4 legendary investors: Warren Buffett, Ray Dalio, Cathie Wood, and Bill Ackman.\\n\\n📋 Commands:\\n/portfolio AAPL:100,BTC:0.5 \- Save holdings\\n/portfolio \- View current portfolio\\n/analyze \- Get AI analysis\\n/risk \- Risk assessment\\n/help \- Show commands\\n\\nStart by adding your portfolio\!",  
        "additionalFields": {}  
      },  
      "id": "65759aa1-cba1-489c-bf79-60fd18cc10e0",  
      "name": "Send Welcome Message",  
      "type": "n8n-nodes-base.telegram",  
      "typeVersion": 1.2,  
      "position": \[  
        0,  
        1536  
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
        "text": "📚 AI Hedge Fund Bot \- Commands\\n\\n/start \- Welcome message\\n/portfolio SYMBOL:QTY,... \- Save portfolio\\n  Example: /portfolio AAPL:100,BTC:0.5,GOLD:50\\n/portfolio \- View current holdings\\n/analyze \- Multi-agent AI analysis\\n/risk \- Risk metrics & assessment\\n/help \- This message\\n\\n💡 Tips:\\n- Use stock tickers (AAPL, TSLA)\\n- International stocks (TSM, BABA)\\n- Crypto symbols (BTC, ETH, SOL, DOGE)\\n- Commodities (GOLD, OIL, COPPER, WHEAT)",  
        "additionalFields": {}  
      },  
      "id": "d0f62205-9fe3-4e8c-bf1b-a3620bdd152a",  
      "name": "Send Help Message",  
      "type": "n8n-nodes-base.telegram",  
      "typeVersion": 1.2,  
      "position": \[  
        0,  
        0  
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
        "assignments": {  
          "assignments": \[  
            {  
              "id": "id-1",  
              "name": "telegram\_id",  
              "value": "={{ $json.telegram\_id }}",  
              "type": "number"  
            },  
            {  
              "id": "id-2",  
              "name": "items",  
              "value": "={{ $json.args.split(',').map(item \=\> { const \[symbol, quantity\] \= item.trim().split(':'); return { symbol: symbol.toUpperCase(), quantity: parseFloat(quantity), telegram\_id: $json.telegram\_id }; }) }}",  
              "type": "array"  
            }  
          \]  
        },  
        "includeOtherFields": true,  
        "options": {}  
      },  
      "id": "78a64757-22e5-40df-8125-4eed21c7ae26",  
      "name": "Parse Portfolio Input",  
      "type": "n8n-nodes-base.set",  
      "typeVersion": 3.4,  
      "position": \[  
        0,  
        192  
      \]  
    },  
    {  
      "parameters": {  
        "tableId": "portfolios",  
        "fieldsUi": {  
          "fieldValues": \[  
            {  
              "fieldId": "telegram\_id",  
              "fieldValue": "={{ $json.telegram\_id }}"  
            },  
            {  
              "fieldId": "symbol",  
              "fieldValue": "={{ $json.symbol }}"  
            },  
            {  
              "fieldId": "quantity",  
              "fieldValue": "={{ $json.quantity }}"  
            }  
          \]  
        }  
      },  
      "id": "395f47db-d705-4062-9a1c-4448d9972214",  
      "name": "Save Portfolio to Supabase",  
      "type": "n8n-nodes-base.supabase",  
      "typeVersion": 1,  
      "position": \[  
        448,  
        192  
      \],  
      "credentials": {  
        "supabaseApi": {  
          "id": "bYsOqgrdmny1xs0X",  
          "name": "Supabase account"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "chatId": "={{ $('Parse Portfolio Input').item.json.telegram\_id }}",  
        "text": "✅ Portfolio saved successfully\!\\n\\nUse /portfolio to view your holdings\\nUse /analyze for AI analysis",  
        "additionalFields": {}  
      },  
      "id": "118418fb-fe02-4f5d-b225-9d2cfbf3a951",  
      "name": "Confirm Portfolio Saved",  
      "type": "n8n-nodes-base.telegram",  
      "typeVersion": 1.2,  
      "position": \[  
        672,  
        192  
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
      "id": "5fe554bd-67f0-4988-bf9e-76c06d572b0f",  
      "name": "Get Portfolio from Supabase",  
      "type": "n8n-nodes-base.supabase",  
      "typeVersion": 1,  
      "position": \[  
        16,  
        784  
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
        "chatId": "={{ $('Command Router').item.json.telegram\_id }}",  
        "text": "={{ \\n  (() \=\> {\\n    const rows \= $json.items ?? \[\];\\n    if (\!rows.length) return \\"📊 Your Portfolio\\\\n━━━━━━━━━━━━━━━\\\\n\\\\n(no holdings yet)\\";\\n    const list \= rows.map(r \=\> \`• ${r.symbol}: ${r.quantity}\`).join(\\"\\\\n\\");\\n    return \`📊 Your Portfolio\\\\n━━━━━━━━━━━━━━━\\\\n\\\\n${list}\\\\n\\\\n💡 Use /analyze for AI insights\`;\\n  })()\\n}}\\n\\n",  
        "additionalFields": {}  
      },  
      "id": "e264ad74-6fe4-499b-87e7-6b82791211c6",  
      "name": "Send Portfolio View",  
      "type": "n8n-nodes-base.telegram",  
      "typeVersion": 1.2,  
      "position": \[  
        672,  
        576  
      \],  
      "webhookId": "8d9a57cf-2a7c-4da5-9636-1c058b2de54c",  
      "credentials": {  
        "telegramApi": {  
          "id": "[enter Telegram Credential ID]",  
          "name": "Telegram account"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "operation": "getAll",  
        "tableId": "portfolios",  
        "returnAll": true,  
        "filters": {  
          "conditions": \[  
            {  
              "keyName": "telegram\_id",  
              "condition": "eq",  
              "keyValue": "={{ $json.telegram\_id }}"  
            }  
          \]  
        }  
      },  
      "id": "9fa0225d-ee52-4ba3-aa4c-221859e7ef8f",  
      "name": "Load Portfolio for Analysis",  
      "type": "n8n-nodes-base.supabase",  
      "typeVersion": 1,  
      "position": \[  
        0,  
        1152  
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
        "jsCode": "const portfolio \= $input.all().map(item \=\> item.json);\\nconst telegram\_id \= $('Command Router').item.json.telegram\_id;\\n\\n// Calculate metrics\\nconst totalPositions \= portfolio.length;\\nconst symbols \= portfolio.map(p \=\> p.symbol).join(', ');\\nconst quantities \= portfolio.map(p \=\> \`${p.symbol}: ${p.quantity}\`).join(', ');\\n\\n// Asset classification\\nconst cryptoSymbols \= \['BTC', 'ETH', 'BNB', 'SOL', 'ADA', 'XRP', 'DOGE'\];\\nconst commoditySymbols \= \['GOLD', 'SILVER', 'OIL', 'GAS', 'COPPER', 'PLATINUM', 'PALLADIUM', 'WHEAT', 'CORN', 'SOYBEAN'\];\\n\\nconst assetTypes \= portfolio.map(p \=\> {\\n  if (cryptoSymbols.includes(p.symbol)) return 'crypto';\\n  if (commoditySymbols.includes(p.symbol)) return 'commodity';\\n  return 'stock';\\n});\\n\\nconst cryptoCount \= assetTypes.filter(t \=\> t \=== 'crypto').length;\\nconst stockCount \= assetTypes.filter(t \=\> t \=== 'stock').length;\\nconst commodityCount \= assetTypes.filter(t \=\> t \=== 'commodity').length;\\n\\nconst portfolioSummary \= \`Portfolio: ${totalPositions} positions\\\\nAssets: ${symbols}\\\\nBreakdown: ${stockCount} stocks, ${cryptoCount} crypto, ${commodityCount} commodities\\\\nQuantities: ${quantities}\`;\\n\\nreturn \[{\\n  json: {\\n    telegram\_id,\\n    portfolio,\\n    portfolioSummary,\\n    totalPositions,\\n    chatInput: \`Analyze this portfolio:\\\\n${portfolioSummary}\`\\n  }\\n}\];"  
      },  
      "id": "76048072-20f4-479a-bc22-ba404022c9f9",  
      "name": "Calculate Portfolio Metrics",  
      "type": "n8n-nodes-base.code",  
      "typeVersion": 2,  
      "position": \[  
        224,  
        1152  
      \]  
    },  
    {  
      "parameters": {  
        "options": {}  
      },  
      "id": "c00a3248-735c-40ce-a45a-b54db4c1c63f",  
      "name": "Warren Buffett Agent",  
      "type": "@n8n/n8n-nodes-langchain.agent",  
      "typeVersion": 3,  
      "position": \[  
        1568,  
        1264  
      \]  
    },  
    {  
      "parameters": {  
        "options": {}  
      },  
      "id": "15fb3990-7bd4-4a7f-9221-67339d302a8d",  
      "name": "Ray Dalio Agent",  
      "type": "@n8n/n8n-nodes-langchain.agent",  
      "typeVersion": 3,  
      "position": \[  
        1568,  
        1744  
      \]  
    },  
    {  
      "parameters": {  
        "numberInputs": 4  
      },  
      "id": "ff082b14-3c31-49e6-a00f-faf61153b69c",  
      "name": "Merge Agent Outputs",  
      "type": "n8n-nodes-base.merge",  
      "typeVersion": 3.2,  
      "position": \[  
        1920,  
        1120  
      \]  
    },  
    {  
      "parameters": {  
        "jsCode": "const items \= $input.all();\\nconst telegram\_id \= $('Command Router').item.json.telegram\_id;\\nconst portfolioData \= $('Calculate Portfolio Metrics').item.json;\\n\\n// Extract agent responses\\nconst buffettResponse \= items\[0\].json.output || items\[0\].json.text || 'Analysis unavailable';\\nconst dalioResponse \= items\[1\].json.output || items\[1\].json.text || 'Analysis unavailable';\\nconst woodResponse \= items\[2\].json.output || items\[2\].json.text || 'Analysis unavailable';\\nconst ackmanResponse \= items\[3\].json.output || items\[3\].json.text || 'Analysis unavailable';\\n\\n// Extract quantitative metrics from Quantitative Analysis node\\nconst quantData \= $('Quantitative Analysis').first()?.json || {};\\nconst sharpeRatio \= quantData.sharpeRatio || 'N/A';\\nconst volatility \= quantData.volatility || 'N/A';\\nconst beta \= quantData.beta || 'N/A';\\nconst alpha \= quantData.alpha || 'N/A';\\nconst maxDrawdown \= quantData.maxDrawdown || 'N/A';\\nconst var95 \= quantData.var95 || 'N/A';\\nconst concentrationIndex \= quantData.concentrationIndex || 'N/A';\\n\\n// Build quantitative metrics section\\nconst quantMetrics \= \`📈 QUANTITATIVE METRICS\\n━━━━━━━━━━━━━━━━━━━\\n\\n• Sharpe Ratio: ${sharpeRatio}\\n• Volatility: ${volatility}\\n• Beta: ${beta}\\n• Alpha: ${alpha}\\n• Max Drawdown: ${maxDrawdown}\\n• VaR (95%): ${var95}\\n• Concentration Index: ${concentrationIndex}\`;\\n\\n// Format output\\nconst formattedMessage \= \`📊 PORTFOLIO ANALYSIS\\n━━━━━━━━━━━━━━━━━━━\\n\\n${portfolioData.portfolioSummary}\\n\\n${quantMetrics}\\n\\n━━━━━━━━━━━━━━━━━━━\\n👔 WARREN BUFFETT\\n\\n${buffettResponse}\\n\\n━━━━━━━━━━━━━━━━━━━\\n🌊 RAY DALIO\\n\\n${dalioResponse}\\n\\n━━━━━━━━━━━━━━━━━━━\\n🚀 CATHIE WOOD\\n\\n${woodResponse}\\n\\n━━━━━━━━━━━━━━━━━━━\\n🎯 BILL ACKMAN\\n\\n${ackmanResponse}\\n\\n━━━━━━━━━━━━━━━━━━━\\n💡 Use /risk for detailed risk metrics\`;\\n\\nreturn \[{\\n  json: {\\n    telegram\_id,\\n    message: formattedMessage\\n  }\\n}\];"  
      },  
      "id": "9d4bc478-7cef-4686-a15a-93476a661770",  
      "name": "Format Analysis Output",  
      "type": "n8n-nodes-base.code",  
      "typeVersion": 2,  
      "position": \[  
        2144,  
        1152  
      \]  
    },  
    {  
      "parameters": {  
        "chatId": "={{ $json.telegram\_id }}",  
        "text": "={{ $json.message }}",  
        "additionalFields": {}  
      },  
      "id": "57d181ea-6e1c-40cb-baaa-c9ee6669224e",  
      "name": "Send Analysis to Telegram",  
      "type": "n8n-nodes-base.telegram",  
      "typeVersion": 1.2,  
      "position": \[  
        2368,  
        1152  
      \],  
      "webhookId": "b8f38362-d575-4b2d-93ad-a2e9f7e988e8",  
      "credentials": {  
        "telegramApi": {  
          "id": "[enter Telegram Credential ID]",  
          "name": "Telegram account"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "operation": "getAll",  
        "tableId": "portfolios",  
        "returnAll": true,  
        "filters": {  
          "conditions": \[  
            {  
              "keyName": "telegram\_id",  
              "condition": "eq",  
              "keyValue": "={{ $json.telegram\_id }}"  
            }  
          \]  
        }  
      },  
      "id": "971cf149-2d85-4c4a-940b-1db0abfd2d1d",  
      "name": "Load Portfolio for Risk",  
      "type": "n8n-nodes-base.supabase",  
      "typeVersion": 1,  
      "position": \[  
        0,  
        1344  
      \],  
      "credentials": {  
        "supabaseApi": {  
          "id": "bYsOqgrdmny1xs0X",  
          "name": "Supabase account"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "jsCode": "const portfolio \= $input.all().map(item \=\> item.json);\\nconst telegram\_id \= $('Command Router').item.json.telegram\_id;\\n\\nif (portfolio.length \=== 0\) {\\n  return \[{\\n    json: {\\n      telegram\_id,\\n      riskMessage: '⚠️ No portfolio found. Use /portfolio to add holdings first.'\\n    }\\n  }\];\\n}\\n\\n// Calculate concentration risk\\nconst totalPositions \= portfolio.length;\\nconst largePositions \= portfolio.filter(p \=\> p.quantity \> 10).length;\\n\\n// Diversification score (simple: based on number of positions)\\nlet diversificationScore \= Math.min(10, totalPositions);\\n\\n// Risk level\\nlet riskLevel \= 'LOW';\\nif (totalPositions \< 3\) riskLevel \= 'HIGH';\\nelse if (totalPositions \< 6\) riskLevel \= 'MODERATE';\\n\\n// Asset type analysis\\nconst cryptoSymbols \= \['BTC', 'ETH', 'BNB', 'SOL', 'ADA', 'XRP', 'DOGE'\];\\nconst commoditySymbols \= \['GOLD', 'SILVER', 'OIL', 'GAS', 'COPPER', 'PLATINUM', 'PALLADIUM', 'WHEAT', 'CORN', 'SOYBEAN'\];\\n\\nconst cryptoCount \= portfolio.filter(p \=\> cryptoSymbols.includes(p.symbol)).length;\\nconst stockCount \= portfolio.filter(p \=\> \!cryptoSymbols.includes(p.symbol) && \!commoditySymbols.includes(p.symbol)).length;\\nconst commodityCount \= portfolio.filter(p \=\> commoditySymbols.includes(p.symbol)).length;\\n\\nconst riskMessage \= \`⚠️ RISK ASSESSMENT\\n━━━━━━━━━━━━━━━━━━━\\n\\n🎯 Risk Level: ${riskLevel}\\n📊 Diversification Score: ${diversificationScore}/10\\n\\n📈 Portfolio Breakdown:\\n• Stocks: ${stockCount} positions\\n• Crypto: ${cryptoCount} positions\\n• Commodities: ${commodityCount} positions\\n\\n⚡ Risk Factors:\\n• Total Positions: ${totalPositions}\\n• Concentration: ${largePositions} large positions\\n• Asset Classes: ${\[stockCount \> 0 ? 'Stocks' : null, cryptoCount \> 0 ? 'Crypto' : null, commodityCount \> 0 ? 'Commodities' : null\].filter(Boolean).join(', ')}\\n\\n💡 Recommendations:\\n${totalPositions \< 5 ? '- Consider adding more positions for diversification\\\\n' : ''}${cryptoCount \> stockCount \+ commodityCount ? '- High crypto exposure \- consider rebalancing\\\\n' : ''}${commodityCount \=== 0 ? '- Add commodities for inflation hedge\\\\n' : ''}\\n\\nUse /analyze for detailed AI insights\`;\\n\\nreturn \[{\\n  json: {\\n    telegram\_id,\\n    riskMessage\\n  }\\n}\];"  
      },  
      "id": "d1459c64-9e8a-4bcc-9fb2-e1f6851bf5dd",  
      "name": "Calculate Risk Metrics",  
      "type": "n8n-nodes-base.code",  
      "typeVersion": 2,  
      "position": \[  
        224,  
        1344  
      \]  
    },  
    {  
      "parameters": {  
        "chatId": "={{ $json.telegram\_id }}",  
        "text": "={{ $json.riskMessage }}",  
        "additionalFields": {}  
      },  
      "id": "ad9d6789-f055-455b-8f87-c3374e23b493",  
      "name": "Send Risk Assessment",  
      "type": "n8n-nodes-base.telegram",  
      "typeVersion": 1.2,  
      "position": \[  
        448,  
        1344  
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
        "jsCode": "const items \= $('Parse Portfolio Input').item.json.items;\\nreturn items.map(item \=\> ({ json: item }));"  
      },  
      "id": "a8ad2f22-265a-4eb0-9a40-3a58adc273a4",  
      "name": "Split Portfolio Items",  
      "type": "n8n-nodes-base.code",  
      "typeVersion": 2,  
      "position": \[  
        224,  
        192  
      \]  
    },  
    {  
      "parameters": {  
        "jsCode": "// Get portfolio data from previous node\\nconst portfolioData \= $input.item.json;\\nconst portfolio \= portfolioData.portfolio;\\nconst telegram\_id \= portfolioData.telegram\_id;\\n\\n// Define known crypto symbols\\nconst cryptoSymbols \= \['BTC', 'ETH', 'BNB', 'SOL', 'ADA', 'XRP', 'DOGE', 'DOT', 'MATIC', 'AVAX', 'LINK', 'UNI', 'ATOM', 'LTC', 'BCH', 'XLM', 'ALGO', 'VET', 'ICP', 'FIL'\];\\n\\n// Define known commodity symbols\\nconst commoditySymbols \= \['GOLD', 'SILVER', 'OIL', 'GAS', 'COPPER', 'PLATINUM', 'PALLADIUM', 'WHEAT', 'CORN', 'SOYBEAN'\];\\n\\n// Define known international stock symbols (ADRs and foreign stocks)\\nconst internationalSymbols \= \['BABA', 'TSM', 'NIO', 'BIDU', 'JD', 'PDD', 'TCEHY', 'ASML', 'SAP', 'NVO', 'UL', 'TM', 'SNY', 'BP', 'HSBC'\];\\n\\n// Extract all symbols from portfolio\\nconst allSymbols \= portfolio.map(p \=\> p.symbol);\\n\\n// Separate into different asset classes\\nconst crypto\_symbols \= allSymbols.filter(symbol \=\> cryptoSymbols.includes(symbol));\\nconst commodity\_symbols \= allSymbols.filter(symbol \=\> commoditySymbols.includes(symbol));\\nconst international\_symbols \= allSymbols.filter(symbol \=\> \\n  internationalSymbols.includes(symbol) || symbol.includes('.') || symbol.includes(':'));\\nconst stock\_symbols \= allSymbols.filter(symbol \=\> \\n  \!cryptoSymbols.includes(symbol) && \\n  \!commoditySymbols.includes(symbol) && \\n  \!internationalSymbols.includes(symbol) && \\n  \!symbol.includes('.') && \\n  \!symbol.includes(':'));\\n\\n// Return structured data\\nreturn \[{\\n  json: {\\n    telegram\_id,\\n    portfolio,\\n    stock\_symbols,\\n    international\_symbols,\\n    crypto\_symbols,\\n    commodity\_symbols,\\n    total\_symbols: allSymbols.length,\\n    stock\_count: stock\_symbols.length,\\n    international\_count: international\_symbols.length,\\n    crypto\_count: crypto\_symbols.length,\\n    commodity\_count: commodity\_symbols.length\\n  }\\n}\];"  
      },  
      "id": "c34f2296-c05d-43d2-aecd-7218682ee533",  
      "name": "Fetch Market Data",  
      "type": "n8n-nodes-base.code",  
      "typeVersion": 2,  
      "position": \[  
        448,  
        1152  
      \]  
    },  
    {  
      "parameters": {  
        "mode": "runOnceForEachItem",  
        "jsCode": "// Aggregate Portfolio Data with Market Prices\\ntry {\\n  const allData \= $input.all();\\n  \\n  // Get portfolio from first execution\\n  const portfolioData \= allData\[0\].json;\\n  const holdings \= portfolioData.holdings || \[\];\\n  const chatId \= portfolioData.chatId;\\n  const userId \= portfolioData.userId;\\n  \\n  // Initialize aggregated data\\n  const enrichedHoldings \= \[\];\\n  let totalValue \= 0;\\n  const assetBreakdown \= {\\n    stocks: { count: 0, value: 0, allocation: 0 },\\n    crypto: { count: 0, value: 0, allocation: 0 },\\n    commodities: { count: 0, value: 0, allocation: 0 },\\n    bonds: { count: 0, value: 0, allocation: 0 }\\n  };\\n  \\n  // Process each holding\\n  for (let i \= 0; i \< holdings.length; i++) {\\n    const holding \= holdings\[i\];\\n    const symbol \= holding.symbol;\\n    const quantity \= holding.quantity || 0;\\n    const assetType \= holding.assetType || 'stock';\\n    \\n    // Find price data for this holding\\n    let currentPrice \= 0;\\n    let priceSource \= 'unknown';\\n    \\n    // Search through all market data responses\\n    for (const item of allData) {\\n      if (\!item.json) continue;\\n      \\n      // Check Polygon stock data\\n      if (item.json.ticker \=== symbol && item.json.results && item.json.results.length \> 0\) {\\n        const result \= item.json.results\[0\];\\n        currentPrice \= result.c || result.vw || 0; // Use close price or volume-weighted\\n        priceSource \= 'polygon';\\n        break;\\n      }\\n      \\n      // Check CoinGecko crypto data (if you have it)\\n      if (item.json\[holding.coinId\]) {\\n        currentPrice \= item.json\[holding.coinId\].usd || 0;\\n        priceSource \= 'coingecko';\\n        break;\\n      }\\n    }\\n    \\n    // Calculate values (with safety checks)\\n    const positionValue \= currentPrice \> 0 ? quantity \* currentPrice : 0;\\n    totalValue \+= positionValue;\\n    \\n    // Update asset breakdown\\n    const assetKey \= assetType.toLowerCase() \+ 's'; // stocks, cryptos, etc\\n    if (assetBreakdown\[assetKey\]) {\\n      assetBreakdown\[assetKey\].count++;\\n      assetBreakdown\[assetKey\].value \+= positionValue;\\n    }\\n    \\n    // Add enriched holding\\n    enrichedHoldings.push({\\n      symbol,\\n      quantity,\\n      assetType,\\n      currentPrice: currentPrice \> 0 ? parseFloat(currentPrice.toFixed(2)) : 0,\\n      positionValue: positionValue \> 0 ? parseFloat(positionValue.toFixed(2)) : 0,\\n      priceSource,\\n      allocation: 0 // Will calculate after total is known\\n    });\\n  }\\n  \\n  // Calculate allocations (only if totalValue \> 0)\\n  if (totalValue \> 0\) {\\n    enrichedHoldings.forEach(holding \=\> {\\n      holding.allocation \= parseFloat(((holding.positionValue / totalValue) \* 100).toFixed(2));\\n    });\\n    \\n    // Calculate asset type allocations\\n    Object.keys(assetBreakdown).forEach(key \=\> {\\n      if (assetBreakdown\[key\].value \> 0\) {\\n        assetBreakdown\[key\].allocation \= parseFloat(((assetBreakdown\[key\].value / totalValue) \* 100).toFixed(2));\\n      }\\n    });\\n  }\\n  \\n  // Calculate risk metrics\\n  const positionCount \= enrichedHoldings.length;\\n  const maxPosition \= enrichedHoldings.length \> 0 \\n    ? Math.max(...enrichedHoldings.map(h \=\> h.allocation)) \\n    : 0;\\n  \\n  const concentrationRisk \= maxPosition \> 20 ? 'HIGH' \\n    : maxPosition \> 10 ? 'MODERATE' \\n    : 'LOW';\\n  \\n  const diversificationScore \= Math.min(10, positionCount);\\n  \\n  // Volatility score based on asset mix\\n  const cryptoWeight \= assetBreakdown.crypto.allocation / 100;\\n  const stockWeight \= assetBreakdown.stocks.allocation / 100;\\n  const volatilityScore \= parseFloat((\\n    cryptoWeight \* 3.0 \+ \\n    stockWeight \* 2.0 \+ \\n    assetBreakdown.commodities.allocation / 100 \* 1.5 \+\\n    assetBreakdown.bonds.allocation / 100 \* 0.5\\n  ).toFixed(1));\\n  \\n  // Return aggregated portfolio\\n  return \[{\\n    portfolio: {\\n      totalValue: parseFloat(totalValue.toFixed(2)),\\n      positionCount,\\n      holdings: enrichedHoldings,\\n      assetBreakdown,\\n      riskMetrics: {\\n        concentrationRisk,\\n        diversificationScore,\\n        volatilityScore,\\n        maxPositionSize: parseFloat(maxPosition.toFixed(2))\\n      }\\n    },\\n    chatId,\\n    userId,\\n    timestamp: new Date().toISOString()\\n  }\];\\n  \\n} catch (error) {\\n  return \[{\\n    error: true,\\n    message: \`Error aggregating portfolio data: ${error.message}\`,\\n    stack: error.stack,\\n    chatId: $input.first().json.chatId || 'unknown'\\n  }\];\\n}"  
      },  
      "id": "9492d010-2189-456e-a40e-cfdfc4679947",  
      "name": "Aggregate Market Data",  
      "type": "n8n-nodes-base.code",  
      "typeVersion": 2,  
      "position": \[  
        1120,  
        1152  
      \]  
    },  
    {  
      "parameters": {  
        "jsCode": "const items \= $input.all();\\nconst telegram\_id \= $('Command Router').item.json.telegram\_id;\\n\\nreturn \[{\\n  json: {\\n    telegram\_id,\\n    itemCount: items.length,\\n    items: items.map(i \=\> i.json),\\n    queryInfo: 'Checking Supabase results'\\n  }\\n}\];"  
      },  
      "id": "fc5a7b79-e0d7-4ee8-8cac-d15f297d7ea1",  
      "name": "Debug Portfolio Query",  
      "type": "n8n-nodes-base.code",  
      "typeVersion": 2,  
      "position": \[  
        240,  
        480  
      \]  
    },  
    {  
      "parameters": {  
        "conditions": {  
          "options": {  
            "caseSensitive": true,  
            "leftValue": "",  
            "typeValidation": "strict",  
            "version": 2  
          },  
          "conditions": \[  
            {  
              "id": "id-1",  
              "leftValue": "={{ $input.all().length }}",  
              "rightValue": 0,  
              "operator": {  
                "type": "number",  
                "operation": "gt"  
              }  
            }  
          \],  
          "combinator": "and"  
        },  
        "options": {}  
      },  
      "id": "b88f1a59-9299-44e8-9479-5c5e09830fff",  
      "name": "Check Portfolio Exists",  
      "type": "n8n-nodes-base.if",  
      "typeVersion": 2.2,  
      "position": \[  
        448,  
        480  
      \]  
    },  
    {  
      "parameters": {  
        "chatId": "={{ $('Command Router').item.json.telegram\_id }}",  
        "text": "📊 Your portfolio is empty\!\\n\\nUse /portfolio SYMBOL:QTY to add holdings.\\n\\nExample:\\n/portfolio AAPL:100,BTC:0.5,GOLD:50",  
        "additionalFields": {}  
      },  
      "id": "0bb49525-1520-4718-a947-b4a79eb723c9",  
      "name": "Send Empty Portfolio Message",  
      "type": "n8n-nodes-base.telegram",  
      "typeVersion": 1.2,  
      "position": \[  
        672,  
        384  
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
        "numberInputs": 5  
      },  
      "id": "6fb78d4f-5d2d-467c-b764-33bf741972dd",  
      "name": "Wait for All API Calls",  
      "type": "n8n-nodes-base.merge",  
      "typeVersion": 3.2,  
      "position": \[  
        896,  
        1104  
      \]  
    },  
    {  
      "parameters": {  
        "options": {}  
      },  
      "id": "f91fd9c1-98c0-4ca0-8b52-5357f86d3dee",  
      "name": "Cathie Wood Agent",  
      "type": "@n8n/n8n-nodes-langchain.agent",  
      "typeVersion": 3,  
      "position": \[  
        1568,  
        448  
      \]  
    },  
    {  
      "parameters": {  
        "options": {}  
      },  
      "id": "ce801ee8-0701-406c-9e42-d2e7ff2c9309",  
      "name": "Bill Ackman Agent",  
      "type": "@n8n/n8n-nodes-langchain.agent",  
      "typeVersion": 3,  
      "position": \[  
        1584,  
        944  
      \]  
    },  
    {  
      "parameters": {  
        "jsCode": "// Get market data from previous node\\nconst marketData \= $input.first().json;\\nconst portfolio \= marketData.portfolio;\\nconst stockPrices \= marketData.stockPrices || {};\\nconst cryptoPrices \= marketData.cryptoPrices || {};\\nconst commodityPrices \= marketData.commodityPrices || {};\\nconst internationalPrices \= marketData.internationalPrices || {};\\nconst telegram\_id \= marketData.telegram\_id;\\n\\n// Combine all price data\\nconst allPrices \= { ...stockPrices, ...cryptoPrices, ...commodityPrices, ...internationalPrices };\\n\\n// Calculate portfolio metrics\\nlet totalValue \= 0;\\nlet weightedReturns \= 0;\\nlet portfolioPositions \= \[\];\\n\\nfor (const holding of portfolio) {\\n  const priceData \= allPrices\[holding.symbol\];\\n  if (priceData) {\\n    const value \= holding.quantity \* priceData.price;\\n    totalValue \+= value;\\n    portfolioPositions.push({\\n      symbol: holding.symbol,\\n      quantity: holding.quantity,\\n      price: priceData.price,\\n      value: value,\\n      dailyReturn: parseFloat(priceData.changePercent) || 0\\n    });\\n  }\\n}\\n\\n// Calculate position weights and weighted returns\\nfor (const position of portfolioPositions) {\\n  position.weight \= (position.value / totalValue) \* 100;\\n  weightedReturns \+= (position.dailyReturn \* position.weight / 100);\\n}\\n\\n// 1\. CONCENTRATION METRICS\\nconst sortedWeights \= portfolioPositions.map(p \=\> p.weight).sort((a, b) \=\> b \- a);\\nconst top3Concentration \= sortedWeights.slice(0, 3).reduce((sum, w) \=\> sum \+ w, 0);\\nconst herfindahlIndex \= sortedWeights.reduce((sum, w) \=\> sum \+ Math.pow(w / 100, 2), 0);\\n\\n// 2\. VOLATILITY ESTIMATION (simplified using daily returns)\\nconst returns \= portfolioPositions.map(p \=\> p.dailyReturn);\\nconst avgReturn \= returns.reduce((sum, r) \=\> sum \+ r, 0\) / returns.length;\\nconst variance \= returns.reduce((sum, r) \=\> sum \+ Math.pow(r \- avgReturn, 2), 0\) / returns.length;\\nconst dailyVolatility \= Math.sqrt(variance);\\nconst annualizedVolatility \= dailyVolatility \* Math.sqrt(252); // 252 trading days\\n\\n// 3\. SHARPE RATIO (assuming 4% risk-free rate)\\nconst riskFreeRate \= 4.0;\\nconst excessReturn \= weightedReturns \- (riskFreeRate / 252); // Daily risk-free rate\\nconst sharpeRatio \= annualizedVolatility \> 0 ? (excessReturn \* Math.sqrt(252)) / annualizedVolatility : 0;\\n\\n// 4\. VALUE AT RISK (VaR) \- 95% confidence, 1-day horizon\\nconst zScore95 \= 1.645; // 95% confidence\\nconst valueAtRisk \= totalValue \* dailyVolatility \* zScore95;\\nconst varPercentage \= (valueAtRisk / totalValue) \* 100;\\n\\n// 5\. MAXIMUM DRAWDOWN ESTIMATION (using current daily changes)\\nconst negativeReturns \= returns.filter(r \=\> r \< 0);\\nconst maxDailyLoss \= negativeReturns.length \> 0 ? Math.min(...negativeReturns) : 0;\\nconst estimatedMaxDrawdown \= maxDailyLoss \* 1.5; // Rough estimate\\n\\n// 6\. BETA & ALPHA (simplified \- using average market return as proxy)\\nconst marketReturn \= 0.10; // Assume 10% annual market return\\nconst portfolioAnnualReturn \= weightedReturns \* 252;\\nconst beta \= annualizedVolatility / 15; // Rough estimate using 15% market volatility\\nconst alpha \= portfolioAnnualReturn \- (riskFreeRate \+ beta \* (marketReturn \- riskFreeRate));\\n\\n// 7\. MOMENTUM INDICATORS\\nconst positiveReturns \= returns.filter(r \=\> r \> 0).length;\\nconst momentumScore \= (positiveReturns / returns.length) \* 100;\\nconst avgPositiveReturn \= returns.filter(r \=\> r \> 0).reduce((sum, r) \=\> sum \+ r, 0\) / positiveReturns || 0;\\nconst avgNegativeReturn \= returns.filter(r \=\> r \< 0).reduce((sum, r) \=\> sum \+ r, 0\) / negativeReturns.length || 0;\\nconst winLossRatio \= avgNegativeReturn \!== 0 ? Math.abs(avgPositiveReturn / avgNegativeReturn) : 0;\\n\\n// 8\. CORRELATION MATRIX (simplified pairwise)\\nconst correlationPairs \= \[\];\\nfor (let i \= 0; i \< portfolioPositions.length; i++) {\\n  for (let j \= i \+ 1; j \< portfolioPositions.length; j++) {\\n    const pos1 \= portfolioPositions\[i\];\\n    const pos2 \= portfolioPositions\[j\];\\n    // Simplified correlation based on return direction\\n    const correlation \= (pos1.dailyReturn \* pos2.dailyReturn \> 0\) ? 0.7 : \-0.3;\\n    correlationPairs.push({\\n      pair: \`${pos1.symbol}-${pos2.symbol}\`,\\n      correlation: correlation.toFixed(2)\\n    });\\n  }\\n}\\n\\n// 9\. RISK-ADJUSTED METRICS\\nconst sortinoRatio \= dailyVolatility \> 0 ? (excessReturn \* Math.sqrt(252)) / (Math.abs(avgNegativeReturn) \* Math.sqrt(252)) : 0;\\nconst calmarRatio \= estimatedMaxDrawdown \!== 0 ? portfolioAnnualReturn / Math.abs(estimatedMaxDrawdown) : 0;\\n\\n// Format quantitative analysis report\\nconst quantReport \= \`📊 QUANTITATIVE ANALYSIS\\n━━━━━━━━━━━━━━━━━━━━━━━━\\n\\n💰 PORTFOLIO VALUE: $${totalValue.toFixed(2)}\\n📈 Daily Return: ${weightedReturns.toFixed(2)}%\\n📊 Annualized Return: ${portfolioAnnualReturn.toFixed(2)}%\\n\\n━━━━━━━━━━━━━━━━━━━━━━━━\\n⚡ RISK METRICS\\n\\n• Volatility (Annual): ${annualizedVolatility.toFixed(2)}%\\n• Sharpe Ratio: ${sharpeRatio.toFixed(2)}\\n• Sortino Ratio: ${sortinoRatio.toFixed(2)}\\n• Beta: ${beta.toFixed(2)}\\n• Alpha: ${alpha.toFixed(2)}%\\n\\n━━━━━━━━━━━━━━━━━━━━━━━━\\n📉 DOWNSIDE RISK\\n\\n• Value at Risk (95%): $${valueAtRisk.toFixed(2)} (${varPercentage.toFixed(2)}%)\\n• Est. Max Drawdown: ${estimatedMaxDrawdown.toFixed(2)}%\\n• Calmar Ratio: ${calmarRatio.toFixed(2)}\\n\\n━━━━━━━━━━━━━━━━━━━━━━━━\\n🎯 CONCENTRATION\\n\\n• Top 3 Holdings: ${top3Concentration.toFixed(1)}%\\n• Herfindahl Index: ${herfindahlIndex.toFixed(3)}\\n• Diversification: ${herfindahlIndex \< 0.15 ? 'Well Diversified' : herfindahlIndex \< 0.25 ? 'Moderate' : 'Concentrated'}\\n\\n━━━━━━━━━━━━━━━━━━━━━━━━\\n📈 MOMENTUM\\n\\n• Momentum Score: ${momentumScore.toFixed(1)}%\\n• Win/Loss Ratio: ${winLossRatio.toFixed(2)}\\n• Avg Win: ${avgPositiveReturn.toFixed(2)}%\\n• Avg Loss: ${avgNegativeReturn.toFixed(2)}%\\n\\n━━━━━━━━━━━━━━━━━━━━━━━━\\n📊 POSITION BREAKDOWN\\n\\n${portfolioPositions.map(p \=\> \`• ${p.symbol}: ${p.weight.toFixed(1)}% ($${p.value.toFixed(2)})\`).join('\\\\n')}\\n\\n━━━━━━━━━━━━━━━━━━━━━━━━\\n🔗 TOP CORRELATIONS\\n\\n${correlationPairs.slice(0, 5).map(c \=\> \`• ${c.pair}: ${c.correlation}\`).join('\\\\n')}\`;\\n\\n// Create enhanced market context with quantitative metrics\\nconst enhancedMarketContext \= \`${marketData.marketContext}\\\\n\\\\n${quantReport}\`;\\n\\nreturn {\\n  json: {\\n    telegram\_id,\\n    portfolio,\\n    marketContext: enhancedMarketContext,\\n    quantitativeMetrics: {\\n      totalValue,\\n      dailyReturn: weightedReturns,\\n      annualizedReturn: portfolioAnnualReturn,\\n      annualizedVolatility,\\n      sharpeRatio,\\n      sortinoRatio,\\n      beta,\\n      alpha,\\n      valueAtRisk,\\n      varPercentage,\\n      maxDrawdown: estimatedMaxDrawdown,\\n      calmarRatio,\\n      top3Concentration,\\n      herfindahlIndex,\\n      momentumScore,\\n      winLossRatio,\\n      portfolioPositions,\\n      correlationPairs\\n    },\\n    quantReport\\n  }\\n};"  
      },  
      "id": "61839d89-0f55-4853-a114-e26edde1da77",  
      "name": "Quantitative Analysis",  
      "type": "n8n-nodes-base.code",  
      "typeVersion": 2,  
      "position": \[  
        1344,  
        1152  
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
        1344,  
        960  
      \],  
      "id": "a95dfcf2-bfb7-499b-8d87-aa7d505d7b75",  
      "name": "OpenAI Chat Model",  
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
        1344,  
        1488  
      \],  
      "id": "5c9fc857-7d4d-4f67-9569-09a52ead7b39",  
      "name": "Gemini 3",  
      "credentials": {  
        "openRouterApi": {  
          "id": "3Y5N7fEafuC5fa2F",  
          "name": "OpenRouter account 2"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "httpMethod": "POST",  
        "path": "b1641c45-d528-416f-8e6e-4957fd690843",  
        "options": {}  
      },  
      "type": "n8n-nodes-base.webhook",  
      "typeVersion": 2.1,  
      "position": \[  
        \-672,  
        576  
      \],  
      "id": "0c0b6612-9a55-4de6-9df9-95032d93bb3d",  
      "name": "Webhook",  
      "webhookId": "b1641c45-d528-416f-8e6e-4957fd690843"  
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
        672,  
        1024  
      \],  
      "id": "df505c74-38f8-43db-ad4d-13ead95427ee",  
      "name": "Historical Market Capitalization 1",  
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
        672,  
        1200  
      \],  
      "id": "9ee0dadc-1d0c-4070-9138-07e96c0f414a",  
      "name": "Historical & Upcoming Dividends API1",  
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
        672,  
        832  
      \],  
      "id": "f91bd814-747d-43f6-a7fb-5751e51fd7e4",  
      "name": "Historical & Upcoming Earnings API",  
      "alwaysOutputData": true,  
      "retryOnFail": false  
    },  
    {  
      "parameters": {  
        "language": "python",  
        "pythonCode": "import yfinance as yf\\nimport numpy as np\\n\\ndef calculate\_dcf(ticker, growth\_rate=0.05, discount\_rate=0.10, years=5):\\n    \\"\\"\\"\\n    Führt eine vereinfachte DCF-Analyse für eine Aktie durch.\\n    \\n    Args:\\n        ticker (str): Das Aktiensymbol (z.B. \\"AAPL\\").\\n        growth\_rate (float): Erwartetes Wachstum des Free Cash Flow.\\n        discount\_rate (float): Abzinsungsfaktor (WACC).\\n        years (int): Prognosezeitraum.\\n        \\n    Returns:\\n        dict: Fair Value pro Aktie und Details.\\n    \\"\\"\\"\\n    \# 1\. Daten holen\\n    stock \= yf.Ticker(ticker)\\n    info \= stock.info\\n    \\n    \# Free Cash Flow (FCF) abrufen (oft der letzte verfügbare Wert)\\n    try:\\n        fcf \= info.get('freeCashflow')\\n        shares\_outstanding \= info.get('sharesOutstanding')\\n        \\n        if not fcf or not shares\_outstanding:\\n            return \\"Daten für FCF oder Aktienanzahl nicht gefunden.\\"\\n            \\n    except Exception as e:\\n        return f\\"Fehler beim Datenabruf: {e}\\"\\n\\n    \# 2\. Prognose der zukünftigen Cashflows\\n    future\_cash\_flows \= \[\]\\n    for i in range(1, years \+ 1):\\n        fcf\_projected \= fcf \* ((1 \+ growth\_rate) \*\* i)\\n        \# Abzinsen auf den heutigen Wert\\n        discounted\_fcf \= fcf\_projected / ((1 \+ discount\_rate) \*\* i)\\n        future\_cash\_flows.append(discounted\_fcf)\\n\\n    \# 3\. Terminal Value (Ewige Rente) berechnen\\n    \# Annahme: Ewiges Wachstum von 2.5% (konservativ)\\n    perpetual\_growth \= 0.025\\n    terminal\_value \= (fcf \* ((1 \+ growth\_rate) \*\* years) \* (1 \+ perpetual\_growth)) / (discount\_rate \- perpetual\_growth)\\n    discounted\_terminal\_value \= terminal\_value / ((1 \+ discount\_rate) \*\* years)\\n\\n    \# 4\. Summe bilden (Enterprise Value)\\n    total\_dcf\_value \= sum(future\_cash\_flows) \+ discounted\_terminal\_value\\n    \\n    \# 5\. Fair Value pro Aktie\\n    fair\_value\_per\_share \= total\_dcf\_value / shares\_outstanding\\n    current\_price \= info.get('currentPrice')\\n\\n    return {\\n        \\"Ticker\\": ticker,\\n        \\"Current Price\\": current\_price,\\n        \\"Fair Value (DCF)\\": round(fair\_value\_per\_share, 2),\\n        \\"Undervalued\\": fair\_value\_per\_share \> current\_price,\\n        \\"Margin of Safety\\": f\\"{round(((fair\_value\_per\_share \- current\_price) / fair\_value\_per\_share) \* 100, 1)}%\\"\\n    }\\n\\n\# Testlauf\\nprint(calculate\_dcf(\\"MSFT\\", growth\_rate=0.12, discount\_rate=0.09))"  
      },  
      "type": "@n8n/n8n-nodes-langchain.toolCode",  
      "typeVersion": 1.3,  
      "position": \[  
        1728,  
        1120  
      \],  
      "id": "c2b33ad0-9dbe-4e62-84a9-6d2e72c9d809",  
      "name": "DCF Tool"  
    },  
    {  
      "parameters": {  
        "language": "python",  
        "pythonCode": "const portfolio \= $input.all().map(item \=\> item.json);\\nconst telegram\_id \= $('Command Router').item.json.telegram\_id;\\n\\n// Calculate metrics\\nconst totalPositions \= portfolio.length;\\nconst symbols \= portfolio.map(p \=\> p.symbol).join(', ');\\nconst quantities \= portfolio.map(p \=\> \`${p.symbol}: ${p.quantity}\`).join(', ');\\n\\n// Asset classification\\nconst cryptoSymbols \= \['BTC', 'ETH', 'BNB', 'SOL', 'ADA', 'XRP', 'DOGE'\];\\nconst commoditySymbols \= \['GOLD', 'SILVER', 'OIL', 'GAS', 'COPPER', 'PLATINUM', 'PALLADIUM', 'WHEAT', 'CORN', 'SOYBEAN'\];\\n\\nconst assetTypes \= portfolio.map(p \=\> {\\n  if (cryptoSymbols.includes(p.symbol)) return 'crypto';\\n  if (commoditySymbols.includes(p.symbol)) return 'commodity';\\n  return 'stock';\\n});\\n\\nconst cryptoCount \= assetTypes.filter(t \=\> t \=== 'crypto').length;\\nconst stockCount \= assetTypes.filter(t \=\> t \=== 'stock').length;\\nconst commodityCount \= assetTypes.filter(t \=\> t \=== 'commodity').length;\\n\\nconst portfolioSummary \= \`Portfolio: ${totalPositions} positions\\\\nAssets: ${symbols}\\\\nBreakdown: ${stockCount} stocks, ${cryptoCount} crypto, ${commodityCount} commodities\\\\nQuantities: ${quantities}\`;\\n\\nreturn \[{\\n  json: {\\n    telegram\_id,\\n    portfolio,\\n    portfolioSummary,\\n    totalPositions,\\n    chatInput: \`Analyze this portfolio:\\\\n${portfolioSummary}\`\\n  }\\n}\];"  
      },  
      "type": "@n8n/n8n-nodes-langchain.toolCode",  
      "typeVersion": 1.3,  
      "position": \[  
        1712,  
        1472  
      \],  
      "id": "4b4d9cf1-9f88-43c0-8e04-f67ad0badf7f",  
      "name": "Risk Calc"  
    }  
  \],  
  "connections": {  
    "Telegram Trigger": {  
      "main": \[  
        \[  
          {  
            "node": "Parse Command",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Parse Command": {  
      "main": \[  
        \[  
          {  
            "node": "Command Router",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Command Router": {  
      "main": \[  
        \[  
          {  
            "node": "Send Welcome Message",  
            "type": "main",  
            "index": 0  
          }  
        \],  
        \[  
          {  
            "node": "Send Help Message",  
            "type": "main",  
            "index": 0  
          }  
        \],  
        \[  
          {  
            "node": "Parse Portfolio Input",  
            "type": "main",  
            "index": 0  
          }  
        \],  
        \[  
          {  
            "node": "Get Portfolio from Supabase",  
            "type": "main",  
            "index": 0  
          }  
        \],  
        \[  
          {  
            "node": "Load Portfolio for Analysis",  
            "type": "main",  
            "index": 0  
          }  
        \],  
        \[  
          {  
            "node": "Load Portfolio for Risk",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Parse Portfolio Input": {  
      "main": \[  
        \[  
          {  
            "node": "Split Portfolio Items",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Save Portfolio to Supabase": {  
      "main": \[  
        \[  
          {  
            "node": "Confirm Portfolio Saved",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Get Portfolio from Supabase": {  
      "main": \[  
        \[  
          {  
            "node": "Debug Portfolio Query",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Load Portfolio for Analysis": {  
      "main": \[  
        \[  
          {  
            "node": "Calculate Portfolio Metrics",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Calculate Portfolio Metrics": {  
      "main": \[  
        \[  
          {  
            "node": "Fetch Market Data",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Warren Buffett Agent": {  
      "main": \[  
        \[  
          {  
            "node": "Merge Agent Outputs",  
            "type": "main",  
            "index": 2  
          }  
        \]  
      \]  
    },  
    "Ray Dalio Agent": {  
      "main": \[  
        \[  
          {  
            "node": "Merge Agent Outputs",  
            "type": "main",  
            "index": 3  
          }  
        \]  
      \]  
    },  
    "Merge Agent Outputs": {  
      "main": \[  
        \[  
          {  
            "node": "Format Analysis Output",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Format Analysis Output": {  
      "main": \[  
        \[  
          {  
            "node": "Send Analysis to Telegram",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Load Portfolio for Risk": {  
      "main": \[  
        \[  
          {  
            "node": "Calculate Risk Metrics",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Calculate Risk Metrics": {  
      "main": \[  
        \[  
          {  
            "node": "Send Risk Assessment",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Split Portfolio Items": {  
      "main": \[  
        \[  
          {  
            "node": "Save Portfolio to Supabase",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Fetch Market Data": {  
      "main": \[  
        \[  
          {  
            "node": "Historical & Upcoming Dividends API1",  
            "type": "main",  
            "index": 0  
          },  
          {  
            "node": "Historical Market Capitalization 1",  
            "type": "main",  
            "index": 0  
          },  
          {  
            "node": "Historical & Upcoming Earnings API",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Aggregate Market Data": {  
      "main": \[  
        \[  
          {  
            "node": "Quantitative Analysis",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Debug Portfolio Query": {  
      "main": \[  
        \[  
          {  
            "node": "Check Portfolio Exists",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Check Portfolio Exists": {  
      "main": \[  
        \[  
          {  
            "node": "Send Portfolio View",  
            "type": "main",  
            "index": 0  
          }  
        \],  
        \[  
          {  
            "node": "Send Empty Portfolio Message",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Wait for All API Calls": {  
      "main": \[  
        \[  
          {  
            "node": "Aggregate Market Data",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Cathie Wood Agent": {  
      "main": \[  
        \[  
          {  
            "node": "Merge Agent Outputs",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Bill Ackman Agent": {  
      "main": \[  
        \[  
          {  
            "node": "Merge Agent Outputs",  
            "type": "main",  
            "index": 1  
          }  
        \]  
      \]  
    },  
    "Quantitative Analysis": {  
      "main": \[  
        \[  
          {  
            "node": "Cathie Wood Agent",  
            "type": "main",  
            "index": 0  
          },  
          {  
            "node": "Bill Ackman Agent",  
            "type": "main",  
            "index": 0  
          },  
          {  
            "node": "Warren Buffett Agent",  
            "type": "main",  
            "index": 0  
          },  
          {  
            "node": "Ray Dalio Agent",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "OpenAI Chat Model": {  
      "ai\_languageModel": \[  
        \[  
          {  
            "node": "Cathie Wood Agent",  
            "type": "ai\_languageModel",  
            "index": 0  
          },  
          {  
            "node": "Bill Ackman Agent",  
            "type": "ai\_languageModel",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Gemini 3": {  
      "ai\_languageModel": \[  
        \[  
          {  
            "node": "Warren Buffett Agent",  
            "type": "ai\_languageModel",  
            "index": 0  
          },  
          {  
            "node": "Ray Dalio Agent",  
            "type": "ai\_languageModel",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Webhook": {  
      "main": \[  
        \[  
          {  
            "node": "Parse Command",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Historical Market Capitalization 1": {  
      "main": \[  
        \[  
          {  
            "node": "Wait for All API Calls",  
            "type": "main",  
            "index": 1  
          }  
        \]  
      \]  
    },  
    "Historical & Upcoming Dividends API1": {  
      "main": \[  
        \[  
          {  
            "node": "Wait for All API Calls",  
            "type": "main",  
            "index": 2  
          }  
        \]  
      \]  
    },  
    "Historical & Upcoming Earnings API": {  
      "main": \[  
        \[  
          {  
            "node": "Wait for All API Calls",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "DCF Tool": {  
      "ai\_tool": \[  
        \[  
          {  
            "node": "Bill Ackman Agent",  
            "type": "ai\_tool",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Risk Calc": {  
      "ai\_tool": \[  
        \[  
          {  
            "node": "Warren Buffett Agent",  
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
