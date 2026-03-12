{  
  "nodes": \[  
    {  
      "parameters": {  
        "resource": "file",  
        "fileId": "={{ $json.message.voice.file\_id }}",  
        "additionalFields": {}  
      },  
      "type": "n8n-nodes-base.telegram",  
      "typeVersion": 1.2,  
      "position": \[  
        1312,  
        3296  
      \],  
      "id": "f1b36f3c-d9bd-4982-851d-4e64d482fa9d",  
      "name": "Audio Download1",  
      "webhookId": "67ced7a1-0cd5-4726-9fa4-cee4c7830bf6",  
      "credentials": {  
        "telegramApi": {  
          "id": "veXiWqWJCXN9hJBK",  
          "name": "ME-Telegram"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "resource": "audio",  
        "modelId": {  
          "\_\_rl": true,  
          "value": "models/gemini-2.5-flash",  
          "mode": "list",  
          "cachedResultName": "models/gemini-2.5-flash"  
        },  
        "inputType": "binary",  
        "options": {}  
      },  
      "type": "@n8n/n8n-nodes-langchain.googleGemini",  
      "typeVersion": 1,  
      "position": \[  
        1312,  
        3520  
      \],  
      "id": "6165df84-f4ff-481a-946f-410fa4473c9f",  
      "name": "Transcribe",  
      "credentials": {  
        "googlePalmApi": {  
          "id": "Es6DkzjKvEqkEqN7",  
          "name": "Google Gemini(PaLM) Api account"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "assignments": {  
          "assignments": \[  
            {  
              "id": "1c39951a-df34-4fc6-b7b1-991bcad6f5d8",  
              "name": "output",  
              "value": "={{ $json.content.parts\[0\].text }}",  
              "type": "string"  
            }  
          \]  
        },  
        "options": {}  
      },  
      "type": "n8n-nodes-base.set",  
      "typeVersion": 3.4,  
      "position": \[  
        1952,  
        3344  
      \],  
      "id": "63002cdc-9451-4c0c-bf13-8385f3a5dc8c",  
      "name": "Bild standardisieren1"  
    },  
    {  
      "parameters": {  
        "resource": "file",  
        "fileId": "={{ $json.message.photo\[2\].file\_id }}",  
        "additionalFields": {}  
      },  
      "type": "n8n-nodes-base.telegram",  
      "typeVersion": 1.2,  
      "position": \[  
        1552,  
        3344  
      \],  
      "id": "a8bdaca5-4178-4ea1-9f09-18ff142ac467",  
      "name": "Bild herunterladen1",  
      "webhookId": "a9600794-89f3-41a4-9885-8a0dd997992c",  
      "credentials": {  
        "telegramApi": {  
          "id": "veXiWqWJCXN9hJBK",  
          "name": "ME-Telegram"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "chatId": "={{ $('Telegram Trigger').item.json.message.chat.id }}",  
        "text": "={{ $json.output.substring(0, 3900\) }}",  
        "additionalFields": {  
          "appendAttribution": false  
        }  
      },  
      "type": "n8n-nodes-base.telegram",  
      "typeVersion": 1.2,  
      "position": \[  
        2112,  
        3344  
      \],  
      "id": "1a258201-60a2-4867-9e1e-8ddc2ba7bdc1",  
      "name": "Nachricht senden",  
      "webhookId": "26d9126a-a881-48d4-bb4f-bfdb62bfdcc1",  
      "alwaysOutputData": false,  
      "credentials": {  
        "telegramApi": {  
          "id": "veXiWqWJCXN9hJBK",  
          "name": "ME-Telegram"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "resource": "image",  
        "operation": "analyze",  
        "modelId": {  
          "\_\_rl": true,  
          "value": "models/gemini-3-flash-preview",  
          "mode": "list",  
          "cachedResultName": "models/gemini-3-flash-preview"  
        },  
        "text": "={{ $('Telegram Trigger').item.json.message.caption || \\"Beschreibe das Bild\\"}}",  
        "inputType": "binary",  
        "options": {}  
      },  
      "type": "@n8n/n8n-nodes-langchain.googleGemini",  
      "typeVersion": 1.1,  
      "position": \[  
        1568,  
        3520  
      \],  
      "id": "a40e5d3d-bd5d-47f4-83d7-75b320431b99",  
      "name": "Analyze an image1",  
      "credentials": {  
        "googlePalmApi": {  
          "id": "Es6DkzjKvEqkEqN7",  
          "name": "Google Gemini(PaLM) Api account"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "jsCode": "// Loop over all incoming items (standard n8n practice)\\nfor (const item of items) {\\n  if (item.binary && item.binary.data) {\\n    let extension \= item.binary.data.fileExtension.toLowerCase();\\n\\n    // FIX: The API requires 'image/jpeg', but the file extension is likely 'jpg'\\n    if (extension \=== 'jpg') {\\n      extension \= 'jpeg';\\n    }\\n\\n    // Set the correct MIME type\\n    item.binary.data.mimeType \= \`image/${extension}\`;\\n  }\\n}\\n\\nreturn items;"  
      },  
      "type": "n8n-nodes-base.code",  
      "typeVersion": 2,  
      "position": \[  
        1760,  
        3344  
      \],  
      "id": "aed8dd48-1ac9-4a33-8643-0627d7ca8512",  
      "name": "L4\_Image\_Format"  
    },  
    {  
      "parameters": {  
        "content": "\#\# Audio Transcription",  
        "height": 448,  
        "width": 248,  
        "color": 5  
      },  
      "type": "n8n-nodes-base.stickyNote",  
      "typeVersion": 1,  
      "position": \[  
        1248,  
        3216  
      \],  
      "id": "1aecf49b-3063-4e1a-b9e8-61f97ba17a54",  
      "name": "Sticky Note13"  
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
              "id": "77c50e72-fed7-4627-a156-078efc39b8d5",  
              "leftValue": "={{ $json.text }} {{ $json.conten\\nt. parts \[0\].text }}",  
              "rightValue": "Sprachnachricht",  
              "operator": {  
                "type": "string",  
                "operation": "contains"  
              }  
            },  
            {  
              "id": "b5975b9b-831f-42c8-873a-fc7751687c19",  
              "leftValue": "={{ $json.text }} {{ $json.conten\\nt. parts \[0\].text }}",  
              "rightValue": "Sprachmemo",  
              "operator": {  
                "type": "string",  
                "operation": "contains"  
              }  
            },  
            {  
              "id": "57348505-582a-4dad-8f5e-526adcf168d6",  
              "leftValue": "={{ $json.text }} {{ $json.conten\\nt. parts \[0\].text }}",  
              "rightValue": "(Sprach-)Nachricht",  
              "operator": {  
                "type": "string",  
                "operation": "equals",  
                "name": "filter.operator.equals"  
              }  
            }  
          \],  
          "combinator": "or"  
        },  
        "options": {}  
      },  
      "type": "n8n-nodes-base.if",  
      "typeVersion": 2.2,  
      "position": \[  
        1312,  
        3728  
      \],  
      "id": "ec80cfe8-6ce3-47f6-901a-14fde780560b",  
      "name": "Mit Sprache antworten1"  
    },  
    {  
      "parameters": {  
        "resource": "audio",  
        "input": "={{ $('ME\_CIO\_BOT').item.json.output }}",  
        "voice": "nova",  
        "options": {}  
      },  
      "type": "@n8n/n8n-nodes-langchain.openAi",  
      "typeVersion": 1.8,  
      "position": \[  
        1584,  
        3792  
      \],  
      "id": "54e1a4c4-82fb-48b9-b416-e5c5c876f937",  
      "name": "Audio generieren1",  
      "credentials": {  
        "openAiApi": {  
          "id": "[enter OpenAI Credential ID]",  
          "name": "OpenAi account 2"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "operation": "sendAudio",  
        "chatId": "={{ $('Telegram Trigger1').item.json.message.chat.id }}",  
        "binaryData": true,  
        "additionalFields": {}  
      },  
      "type": "n8n-nodes-base.telegram",  
      "typeVersion": 1.2,  
      "position": \[  
        1776,  
        3792  
      \],  
      "id": "f062b7e9-92d7-40d0-a239-ece1e9f6b007",  
      "name": "Audio senden1",  
      "webhookId": "ae79eeae-f6fd-4c7d-b199-8cc01e31caa4",  
      "credentials": {  
        "telegramApi": {  
          "id": "[enter Telegram Credential ID]",  
          "name": "Telegram account"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "content": "\#\#\# tausche gegen Gemini",  
        "height": 248,  
        "color": 6  
      },  
      "type": "n8n-nodes-base.stickyNote",  
      "typeVersion": 1,  
      "position": \[  
        1520,  
        3728  
      \],  
      "id": "b8794a80-8fbe-4131-b5b2-d4f420f8a6a9",  
      "name": "Sticky Note14"  
    },  
    {  
      "parameters": {  
        "content": "\#\# Audio Generation",  
        "height": 336,  
        "width": 856,  
        "color": 5  
      },  
      "type": "n8n-nodes-base.stickyNote",  
      "typeVersion": 1,  
      "position": \[  
        1248,  
        3680  
      \],  
      "id": "5a2e3439-789e-4124-a7da-0bd4d8547be0",  
      "name": "Sticky Note15"  
    },  
    {  
      "parameters": {  
        "resource": "speech",  
        "voice": {  
          "\_\_rl": true,  
          "value": "Cqbq4nsuUe1we6J45miU",  
          "mode": "list",  
          "cachedResultName": "Helmut \- News & Anchorman"  
        },  
        "text": "={{ $('A2\_Podcast Writer').item.json.output }}\\n\\n\[warmly\] Das war eine Kasona Production. \[pause duration=\\"0.5s\\"\] Neben diesem Podcast erhalten andere Teilnehmer ebenfalls personalisiertes Coaching zu ihren aktuellen Projekten. Melden Sie sich bei uns für eine kostenlose Hörprobe.",  
        "additionalOptions": {  
          "model": {  
            "\_\_rl": true,  
            "value": "eleven\_v3",  
            "mode": "list",  
            "cachedResultName": "Eleven v3 (alpha)"  
          },  
          "outputFormat": "mp3\_44100\_128",  
          "voiceSettings": "{\\n  \\"stability\\": 0.5,\\n  \\"similarity\_boost\\": 0.75,\\n  \\"style\\": 0,\\n  \\"use\_speaker\_boost\\": true,\\n  \\"speed\\": 1\\n}"  
        },  
        "requestOptions": {}  
      },  
      "type": "@elevenlabs/n8n-nodes-elevenlabs.elevenLabs",  
      "typeVersion": 1,  
      "position": \[  
        1584,  
        4096  
      \],  
      "id": "6527db74-b2d3-4466-bf58-c656f92fa1df",  
      "name": "Podcast Generation",  
      "credentials": {  
        "elevenLabsApi": {  
          "id": "[enter ElevenLabs Credential ID]",  
          "name": "ElevenLabs account"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "sendTo": "julian@elvision-analytics.com",  
        "subject": "=KASONA Podcast \- Portfolio Briefing",  
        "message": "=hier der Pod",  
        "options": {  
          "attachmentsUi": {  
            "attachmentsBinary": \[  
              {}  
            \]  
          }  
        }  
      },  
      "type": "n8n-nodes-base.gmail",  
      "typeVersion": 2.1,  
      "position": \[  
        1808,  
        4000  
      \],  
      "id": "f0435fd9-e398-4539-8313-95843b21fce9",  
      "name": "Send a message7",  
      "webhookId": "620b6bf0-3959-4dcc-8679-17683e217a22",  
      "credentials": {  
        "gmailOAuth2": {  
          "id": "[enter Gmail Credential ID]",  
          "name": "Gmail account"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "name": "=Markus-Podcast-{{ $now.toFormat('yyyy-MM-dd') }}.mp3",  
        "driveId": {  
          "\_\_rl": true,  
          "value": "0APeJzJnnLIenUk9PVA",  
          "mode": "list",  
          "cachedResultName": "K3-Content-Creation",  
          "cachedResultUrl": "https://drive.google.com/drive/folders/0APeJzJnnLIenUk9PVA"  
        },  
        "folderId": {  
          "\_\_rl": true,  
          "value": "1mLP\_1EljyY7MRhflsVYX6UdN59FweYl3",  
          "mode": "list",  
          "cachedResultName": "Weekly Podcasts",  
          "cachedResultUrl": "https://drive.google.com/drive/folders/1mLP\_1EljyY7MRhflsVYX6UdN59FweYl3"  
        },  
        "options": {}  
      },  
      "type": "n8n-nodes-base.googleDrive",  
      "typeVersion": 3,  
      "position": \[  
        1808,  
        4176  
      \],  
      "id": "4fdc62ad-165f-4ec5-b303-15b7e81f5ba0",  
      "name": "Upload file",  
      "credentials": {  
        "googleDriveOAuth2Api": {  
          "id": "[enter Google Drive Credential ID]",  
          "name": "Google Drive account"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "content": "\#\# Podcast Generation",  
        "height": 336,  
        "width": 856,  
        "color": 5  
      },  
      "type": "n8n-nodes-base.stickyNote",  
      "typeVersion": 1,  
      "position": \[  
        1248,  
        4032  
      \],  
      "id": "ec075f9f-6a46-45f7-aafe-cca757e188cf",  
      "name": "Sticky Note20"  
    }  
  \],  
  "connections": {  
    "Audio Download1": {  
      "main": \[  
        \[  
          {  
            "node": "Transcribe",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Bild standardisieren1": {  
      "main": \[  
        \[  
          {  
            "node": "Nachricht senden",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Bild herunterladen1": {  
      "main": \[  
        \[  
          {  
            "node": "L4\_Image\_Format",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Analyze an image1": {  
      "main": \[  
        \[  
          {  
            "node": "Bild standardisieren1",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "L4\_Image\_Format": {  
      "main": \[  
        \[  
          {  
            "node": "Analyze an image1",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Mit Sprache antworten1": {  
      "main": \[  
        \[  
          {  
            "node": "Audio generieren1",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Audio generieren1": {  
      "main": \[  
        \[  
          {  
            "node": "Audio senden1",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "Podcast Generation": {  
      "main": \[  
        \[  
          {  
            "node": "Send a message7",  
            "type": "main",  
            "index": 0  
          },  
          {  
            "node": "Upload file",  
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
