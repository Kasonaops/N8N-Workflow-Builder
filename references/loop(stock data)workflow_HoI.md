{  
  "nodes": \[  
    {  
      "parameters": {  
        "options": {  
          "reset": false  
        }  
      },  
      "type": "n8n-nodes-base.splitInBatches",  
      "typeVersion": 3,  
      "position": \[  
        \-1136,  
        2576  
      \],  
      "id": "a21cd2e9-dc5d-41bf-84e6-b41654ca97b4",  
      "name": "L4\_Checks News Per Stock"  
    },  
    {  
      "parameters": {  
        "assignments": {  
          "assignments": \[  
            {  
              "id": "eaf70a83-f864-4861-b3c2-0ba814ef4dfb",  
              "name": "headline",  
              "value": "={{ $json.title }}",  
              "type": "string"  
            },  
            {  
              "id": "1dc7ba11-3139-4b44-ac10-46eb4dafb74a",  
              "name": "summary",  
              "value": "={{ $json.content }}",  
              "type": "string"  
            },  
            {  
              "id": "0b605a35-f00f-42ee-8d59-d42bafb9533e",  
              "name": "url",  
              "value": "={{ $json.link }}",  
              "type": "string"  
            },  
            {  
              "id": "1649cc20-1ebc-4fa9-8251-7e726b0e9a1d",  
              "name": "date",  
              "value": "={{ $json.date }}",  
              "type": "string"  
            },  
            {  
              "id": "695a4768-4ee2-4ac1-b35a-e3d58f22022f",  
              "name": "symbols",  
              "value": "={{ $json.symbols }}",  
              "type": "string"  
            },  
            {  
              "id": "d228774a-74ce-44ec-9f4c-b0e5759ce24f",  
              "name": "Sentiment",  
              "value": "=polarity: {{ $json.sentiment.polarity }}; negativity: {{ $json.sentiment.neg }}; neutrality {{ $json.sentiment.neu }}; positivity: {{ $json.sentiment.pos }}",  
              "type": "string"  
            },  
            {  
              "id": "4dcd9783-8e81-46f4-858e-ef063ba93d4e",  
              "name": "stock\_ticker\_context",  
              "value": "=={{ $('L4\_Checks News Per Stock').first().json.eodhd\_ticker }}",  
              "type": "string"  
            },  
            {  
              "id": "a6a96557-a063-4014-b1f1-2630044274e4",  
              "name": "",  
              "value": "",  
              "type": "string"  
            }  
          \]  
        },  
        "options": {}  
      },  
      "type": "n8n-nodes-base.set",  
      "typeVersion": 3.4,  
      "position": \[  
        \-1120,  
        2896  
      \],  
      "id": "561acf13-8468-43de-a8ba-008c567df152",  
      "name": "L4\_EOD\_Financial\_News\_Loop"  
    },  
    {  
      "parameters": {  
        "content": "\#\# Get Stock Data 1 by 1\\n",  
        "height": 592,  
        "width": 336,  
        "color": 7  
      },  
      "type": "n8n-nodes-base.stickyNote",  
      "position": \[  
        \-1264,  
        2512  
      \],  
      "typeVersion": 1,  
      "id": "0c5d550f-cf2b-4d90-9ed5-43d68509f766",  
      "name": "Sticky Note17"  
    },  
    {  
      "parameters": {},  
      "type": "n8n-nodes-base.wait",  
      "typeVersion": 1.1,  
      "position": \[  
        \-1120,  
        2736  
      \],  
      "id": "a9002676-b3ea-4bc5-82a2-c94a09b5463e",  
      "name": "L4\_Wait\_After\_API\_Call",  
      "webhookId": "0b36225c-e32a-4c51-9eea-930c5994e0c2"  
    }  
  \],  
  "connections": {  
    "L4\_Checks News Per Stock": {  
      "main": \[  
        \[\],  
        \[  
          {  
            "node": "L4\_Wait\_After\_API\_Call",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "L4\_EOD\_Financial\_News\_Loop": {  
      "main": \[  
        \[  
          {  
            "node": "L4\_Checks News Per Stock",  
            "type": "main",  
            "index": 0  
          }  
        \]  
      \]  
    },  
    "L4\_Wait\_After\_API\_Call": {  
      "main": \[  
        \[  
          {  
            "node": "L4\_EOD\_Financial\_News\_Loop",  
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
