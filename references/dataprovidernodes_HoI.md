{  
  "nodes": \[  
    {  
      "parameters": {  
        "options": {}  
      },  
      "id": "6d7b2443-5972-4855-8916-2fde3648a5d6",  
      "name": "Get Stock Data from Polygon1",  
      "type": "n8n-nodes-base.httpRequest",  
      "typeVersion": 4.3,  
      "position": \[  
        \-688,  
        3296  
      \]  
    },  
    {  
      "parameters": {  
        "options": {}  
      },  
      "id": "125e8b03-c21c-42a8-9a9c-fadfaa039cb6",  
      "name": "Get Crypto Data from CoinGecko1",  
      "type": "n8n-nodes-base.httpRequest",  
      "typeVersion": 4.3,  
      "position": \[  
        \-688,  
        3680  
      \]  
    },  
    {  
      "parameters": {  
        "options": {}  
      },  
      "id": "3dd96354-9ddb-43e3-bb9d-f5ac547d10dc",  
      "name": "Get News from NewsAPI1",  
      "type": "n8n-nodes-base.httpRequest",  
      "typeVersion": 4.3,  
      "position": \[  
        \-688,  
        3872  
      \]  
    },  
    {  
      "parameters": {  
        "options": {}  
      },  
      "id": "55ea2905-2775-4e9a-bb04-d060eb5f5490",  
      "name": "Get Commodity Data1",  
      "type": "n8n-nodes-base.httpRequest",  
      "typeVersion": 4.3,  
      "position": \[  
        \-352,  
        3312  
      \]  
    },  
    {  
      "parameters": {  
        "options": {}  
      },  
      "id": "4827da7d-97a3-4bad-be14-17fd1557964b",  
      "name": "Get International Stock Data1",  
      "type": "n8n-nodes-base.httpRequest",  
      "typeVersion": 4.3,  
      "position": \[  
        \-688,  
        3488  
      \]  
    },  
    {  
      "parameters": {  
        "content": "\#\#\# used in the template",  
        "height": 880,  
        "width": 272,  
        "color": 2  
      },  
      "type": "n8n-nodes-base.stickyNote",  
      "position": \[  
        \-768,  
        3248  
      \],  
      "typeVersion": 1,  
      "id": "60254d44-b1ce-44ce-be7c-8db336919d70",  
      "name": "Sticky Note3"  
    },  
    {  
      "parameters": {  
        "content": "\#\# Data Provider APIs\\nThis is where our degree of informedness is coming from. If we have the exact data that can answer a question, we are able to give correct answers. \\n(...)\\n",  
        "height": 1408,  
        "width": 752,  
        "color": 4  
      },  
      "type": "n8n-nodes-base.stickyNote",  
      "position": \[  
        \-816,  
        2976  
      \],  
      "typeVersion": 1,  
      "id": "699dbcce-ace6-4751-96f0-b1bf126d4e51",  
      "name": "Sticky Note5"  
    },  
    {  
      "parameters": {  
        "content": "\#\#\# actually in use",  
        "height": 1120,  
        "width": 320,  
        "color": 4  
      },  
      "type": "n8n-nodes-base.stickyNote",  
      "position": \[  
        \-432,  
        3264  
      \],  
      "typeVersion": 1,  
      "id": "4f289106-696f-4f2e-9be3-31031112d1a5",  
      "name": "Sticky Note6"  
    }  
  \],  
  "connections": {},  
  "pinData": {},  
  "meta": {  
    "templateCredsSetupCompleted": true,  
    "instanceId": "[enter Instance ID]"  
  }  
}  
