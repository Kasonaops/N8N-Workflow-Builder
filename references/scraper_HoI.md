{  
  "nodes": \[  
    {  
      "parameters": {  
        "content": "\#\# Scrapers & Crawlers",  
        "height": 864,  
        "width": 752,  
        "color": 4  
      },  
      "type": "n8n-nodes-base.stickyNote",  
      "typeVersion": 1,  
      "position": \[  
        \-1600,  
        4400  
      \],  
      "id": "3730fafd-b0bc-4a35-93ab-25b2f3836664",  
      "name": "Sticky Note25"  
    },  
    {  
      "parameters": {  
        "actorId": {  
          "\_\_rl": true,  
          "value": "aYG0l9s7dbB7j3gbS",  
          "mode": "list",  
          "cachedResultName": "Website Content Crawler (apify/website-content-crawler)",  
          "cachedResultUrl": "https://console.apify.com/actors/aYG0l9s7dbB7j3gbS/input"  
        },  
        "timeout": {}  
      },  
      "type": "@apify/n8n-nodes-apify.apify",  
      "typeVersion": 1,  
      "position": \[  
        \-1520,  
        4496  
      \],  
      "id": "54826f36-b6a1-44fd-ba7a-de8e63ae47fb",  
      "name": "Website Content Crawler",  
      "credentials": {  
        "apifyApi": {  
          "id": "[enter Apify Credential ID]",  
          "name": "JE-APIFY-Account"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "actorId": {  
          "\_\_rl": true,  
          "value": "aYG0l9s7dbB7j3gbS",  
          "mode": "list",  
          "cachedResultName": "Website Content Crawler (apify/website-content-crawler)",  
          "cachedResultUrl": "https://console.apify.com/actors/aYG0l9s7dbB7j3gbS/input"  
        },  
        "timeout": {}  
      },  
      "type": "@apify/n8n-nodes-apify.apifyTool",  
      "typeVersion": 1,  
      "position": \[  
        \-1520,  
        4688  
      \],  
      "id": "fa27b21d-469e-4446-8d7b-fad79c6f88ca",  
      "name": "T-Website Content Crawler",  
      "credentials": {  
        "apifyApi": {  
          "id": "[enter Apify Credential ID]",  
          "name": "JE-APIFY-Account"  
        }  
      }  
    },  
    {  
      "parameters": {  
        "operation": "Run actor and get dataset",  
        "actorId": {  
          "\_\_rl": true,  
          "value": "OytCRkxHIpnXnQiHK",  
          "mode": "list",  
          "cachedResultName": "Glassdoor Company Reviews & Salary Scraper (alizarin\_refrigerator-owner/glassdoor-scraper)",  
          "cachedResultUrl": "https://console.apify.com/actors/OytCRkxHIpnXnQiHK/input"  
        },  
        "customBody": "{\\n    \\"companyName\\": \\"\\",\\n    \\"companyUrl\\": \\"\\",\\n    \\"demoMode\\": false,\\n    \\"includeInterviews\\": false,\\n    \\"includeReviews\\": true,\\n    \\"includeSalaries\\": true,\\n    \\"scrapeType\\": \\"company\_profile\\",\\n    \\"sortBy\\": \\"relevance\\"\\n}",  
        "timeout": {}  
      },  
      "type": "@apify/n8n-nodes-apify.apify",  
      "typeVersion": 1,  
      "position": \[  
        \-1296,  
        4496  
      \],  
      "id": "97ed6cb5-4cfd-4553-832c-0fea462f3864",  
      "name": "Glassdoor",  
      "credentials": {  
        "apifyApi": {  
          "id": "IWpr7KGCoCdi7LHC",  
          "name": "Kasona-APIFY-Account"  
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
