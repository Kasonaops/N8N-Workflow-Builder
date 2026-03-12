{  
  "nodes": \[  
    {  
      "parameters": {  
        "content": "\#\# Formatting / Searching / Filtering (Motor-Öl)\\nUse those nodes to make the workflow as effective and fluent as possible. Those Nodes are needed in the background but are not things where we build an competitive advantage around.\\n",  
        "height": 864,  
        "width": 560,  
        "color": 7  
      },  
      "type": "n8n-nodes-base.stickyNote",  
      "position": \[  
        560,  
        2048  
      \],  
      "typeVersion": 1,  
      "id": "b89570fa-c280-4804-a1d8-2438cbf0afc1",  
      "name": "Sticky Note4"  
    },  
    {  
      "parameters": {  
        "jsCode": "// Get portfolio data from previous node\\nconst portfolioData \= $input.item.json;\\nconst portfolio \= portfolioData.portfolio;\\nconst telegram\_id \= portfolioData.telegram\_id;\\n\\n// Define known crypto symbols\\nconst cryptoSymbols \= \['BTC', 'ETH', 'BNB', 'SOL', 'ADA', 'XRP', 'DOGE', 'DOT', 'MATIC', 'AVAX', 'LINK', 'UNI', 'ATOM', 'LTC', 'BCH', 'XLM', 'ALGO', 'VET', 'ICP', 'FIL'\];\\n\\n// Define known commodity symbols\\nconst commoditySymbols \= \['GOLD', 'SILVER', 'OIL', 'GAS', 'COPPER', 'PLATINUM', 'PALLADIUM', 'WHEAT', 'CORN', 'SOYBEAN'\];\\n\\n// Define known international stock symbols (ADRs and foreign stocks)\\nconst internationalSymbols \= \['BABA', 'TSM', 'NIO', 'BIDU', 'JD', 'PDD', 'TCEHY', 'ASML', 'SAP', 'NVO', 'UL', 'TM', 'SNY', 'BP', 'HSBC'\];\\n\\n// Extract all symbols from portfolio\\nconst allSymbols \= portfolio.map(p \=\> p.symbol);\\n\\n// Separate into different asset classes\\nconst crypto\_symbols \= allSymbols.filter(symbol \=\> cryptoSymbols.includes(symbol));\\nconst commodity\_symbols \= allSymbols.filter(symbol \=\> commoditySymbols.includes(symbol));\\nconst international\_symbols \= allSymbols.filter(symbol \=\> \\n  internationalSymbols.includes(symbol) || symbol.includes('.') || symbol.includes(':'));\\nconst stock\_symbols \= allSymbols.filter(symbol \=\> \\n  \!cryptoSymbols.includes(symbol) && \\n  \!commoditySymbols.includes(symbol) && \\n  \!internationalSymbols.includes(symbol) && \\n  \!symbol.includes('.') && \\n  \!symbol.includes(':'));\\n\\n// Return structured data\\nreturn \[{\\n  json: {\\n    telegram\_id,\\n    portfolio,\\n    stock\_symbols,\\n    international\_symbols,\\n    crypto\_symbols,\\n    commodity\_symbols,\\n    total\_symbols: allSymbols.length,\\n    stock\_count: stock\_symbols.length,\\n    international\_count: international\_symbols.length,\\n    crypto\_count: crypto\_symbols.length,\\n    commodity\_count: commodity\_symbols.length\\n  }\\n}\];"  
      },  
      "id": "bc5fb1d3-c9fa-4e93-a738-3330fcf2cd26",  
      "name": "L4\_Fetch Market Data",  
      "type": "n8n-nodes-base.code",  
      "typeVersion": 2,  
      "position": \[  
        608,  
        2176  
      \]  
    },  
    {  
      "parameters": {  
        "mode": "runOnceForEachItem",  
        "jsCode": "// Aggregate Portfolio Data with Market Prices\\ntry {\\n  const allData \= $input.all();\\n  \\n  // Get portfolio from first execution\\n  const portfolioData \= allData\[0\].json;\\n  const holdings \= portfolioData.holdings || \[\];\\n  const chatId \= portfolioData.chatId;\\n  const userId \= portfolioData.userId;\\n  \\n  // Initialize aggregated data\\n  const enrichedHoldings \= \[\];\\n  let totalValue \= 0;\\n  const assetBreakdown \= {\\n    stocks: { count: 0, value: 0, allocation: 0 },\\n    crypto: { count: 0, value: 0, allocation: 0 },\\n    commodities: { count: 0, value: 0, allocation: 0 },\\n    bonds: { count: 0, value: 0, allocation: 0 }\\n  };\\n  \\n  // Process each holding\\n  for (let i \= 0; i \< holdings.length; i++) {\\n    const holding \= holdings\[i\];\\n    const symbol \= holding.symbol;\\n    const quantity \= holding.quantity || 0;\\n    const assetType \= holding.assetType || 'stock';\\n    \\n    // Find price data for this holding\\n    let currentPrice \= 0;\\n    let priceSource \= 'unknown';\\n    \\n    // Search through all market data responses\\n    for (const item of allData) {\\n      if (\!item.json) continue;\\n      \\n      // Check Polygon stock data\\n      if (item.json.ticker \=== symbol && item.json.results && item.json.results.length \> 0\) {\\n        const result \= item.json.results\[0\];\\n        currentPrice \= result.c || result.vw || 0; // Use close price or volume-weighted\\n        priceSource \= 'polygon';\\n        break;\\n      }\\n      \\n      // Check CoinGecko crypto data (if you have it)\\n      if (item.json\[holding.coinId\]) {\\n        currentPrice \= item.json\[holding.coinId\].usd || 0;\\n        priceSource \= 'coingecko';\\n        break;\\n      }\\n    }\\n    \\n    // Calculate values (with safety checks)\\n    const positionValue \= currentPrice \> 0 ? quantity \* currentPrice : 0;\\n    totalValue \+= positionValue;\\n    \\n    // Update asset breakdown\\n    const assetKey \= assetType.toLowerCase() \+ 's'; // stocks, cryptos, etc\\n    if (assetBreakdown\[assetKey\]) {\\n      assetBreakdown\[assetKey\].count++;\\n      assetBreakdown\[assetKey\].value \+= positionValue;\\n    }\\n    \\n    // Add enriched holding\\n    enrichedHoldings.push({\\n      symbol,\\n      quantity,\\n      assetType,\\n      currentPrice: currentPrice \> 0 ? parseFloat(currentPrice.toFixed(2)) : 0,\\n      positionValue: positionValue \> 0 ? parseFloat(positionValue.toFixed(2)) : 0,\\n      priceSource,\\n      allocation: 0 // Will calculate after total is known\\n    });\\n  }\\n  \\n  // Calculate allocations (only if totalValue \> 0)\\n  if (totalValue \> 0\) {\\n    enrichedHoldings.forEach(holding \=\> {\\n      holding.allocation \= parseFloat(((holding.positionValue / totalValue) \* 100).toFixed(2));\\n    });\\n    \\n    // Calculate asset type allocations\\n    Object.keys(assetBreakdown).forEach(key \=\> {\\n      if (assetBreakdown\[key\].value \> 0\) {\\n        assetBreakdown\[key\].allocation \= parseFloat(((assetBreakdown\[key\].value / totalValue) \* 100).toFixed(2));\\n      }\\n    });\\n  }\\n  \\n  // Calculate risk metrics\\n  const positionCount \= enrichedHoldings.length;\\n  const maxPosition \= enrichedHoldings.length \> 0 \\n    ? Math.max(...enrichedHoldings.map(h \=\> h.allocation)) \\n    : 0;\\n  \\n  const concentrationRisk \= maxPosition \> 20 ? 'HIGH' \\n    : maxPosition \> 10 ? 'MODERATE' \\n    : 'LOW';\\n  \\n  const diversificationScore \= Math.min(10, positionCount);\\n  \\n  // Volatility score based on asset mix\\n  const cryptoWeight \= assetBreakdown.crypto.allocation / 100;\\n  const stockWeight \= assetBreakdown.stocks.allocation / 100;\\n  const volatilityScore \= parseFloat((\\n    cryptoWeight \* 3.0 \+ \\n    stockWeight \* 2.0 \+ \\n    assetBreakdown.commodities.allocation / 100 \* 1.5 \+\\n    assetBreakdown.bonds.allocation / 100 \* 0.5\\n  ).toFixed(1));\\n  \\n  // Return aggregated portfolio\\n  return \[{\\n    portfolio: {\\n      totalValue: parseFloat(totalValue.toFixed(2)),\\n      positionCount,\\n      holdings: enrichedHoldings,\\n      assetBreakdown,\\n      riskMetrics: {\\n        concentrationRisk,\\n        diversificationScore,\\n        volatilityScore,\\n        maxPositionSize: parseFloat(maxPosition.toFixed(2))\\n      }\\n    },\\n    chatId,\\n    userId,\\n    timestamp: new Date().toISOString()\\n  }\];\\n  \\n} catch (error) {\\n  return \[{\\n    error: true,\\n    message: \`Error aggregating portfolio data: ${error.message}\`,\\n    stack: error.stack,\\n    chatId: $input.first().json.chatId || 'unknown'\\n  }\];\\n}"  
      },  
      "id": "5721e52c-8719-49a5-b647-adb5be3af36d",  
      "name": "L4\_Aggregate Market Data",  
      "type": "n8n-nodes-base.code",  
      "typeVersion": 2,  
      "position": \[  
        800,  
        2176  
      \]  
    },  
    {  
      "parameters": {  
        "jsCode": "const items \= $input.all();\\nconst telegram\_id \= $('Command Router').item.json.telegram\_id;\\n\\nreturn \[{\\n  json: {\\n    telegram\_id,\\n    itemCount: items.length,\\n    items: items.map(i \=\> i.json),\\n    queryInfo: 'Checking Supabase results'\\n  }\\n}\];"  
      },  
      "id": "cfd1b1c1-b047-4484-b6f1-f50873070d70",  
      "name": "L4\_Debug Portfolio Query",  
      "type": "n8n-nodes-base.code",  
      "typeVersion": 2,  
      "position": \[  
        608,  
        2352  
      \]  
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
      "id": "1fc11773-5de0-4f3a-acbd-fce9b2cddcc5",  
      "name": "L4\_Parse Portfolio Input",  
      "type": "n8n-nodes-base.set",  
      "typeVersion": 3.4,  
      "position": \[  
        1008,  
        2160  
      \]  
    },  
    {  
      "parameters": {  
        "jsCode": "const items \= $('Parse Portfolio Input').item.json.items;\\nreturn items.map(item \=\> ({ json: item }));"  
      },  
      "id": "711e3332-a6c2-40fe-885f-c8f36efd3db2",  
      "name": "L4\_Split Portfolio Items",  
      "type": "n8n-nodes-base.code",  
      "typeVersion": 2,  
      "position": \[  
        816,  
        2352  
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
                    "leftValue": "={{ $json.message.voice.file\_id }}",  
                    "rightValue": "",  
                    "operator": {  
                      "type": "string",  
                      "operation": "exists",  
                      "singleValue": true  
                    }  
                  }  
                \],  
                "combinator": "and"  
              },  
              "renameOutput": true,  
              "outputKey": "Audio"  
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
                    "id": "3388ce7f-5682-4851-8fce-65cd19c74ab1",  
                    "leftValue": "={{ $json.message.text }}",  
                    "rightValue": "",  
                    "operator": {  
                      "type": "string",  
                      "operation": "exists",  
                      "singleValue": true  
                    }  
                  }  
                \],  
                "combinator": "and"  
              },  
              "renameOutput": true,  
              "outputKey": "Text"  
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
                    "id": "8c967cd2-c18e-430d-a931-2866d1094eb2",  
                    "leftValue": "={{ $json.message.photo }}",  
                    "rightValue": "",  
                    "operator": {  
                      "type": "array",  
                      "operation": "exists",  
                      "singleValue": true  
                    }  
                  }  
                \],  
                "combinator": "and"  
              },  
              "renameOutput": true,  
              "outputKey": "Bild"  
            }  
          \]  
        },  
        "options": {}  
      },  
      "type": "n8n-nodes-base.switch",  
      "typeVersion": 3.2,  
      "position": \[  
        992,  
        2432  
      \],  
      "id": "39d24140-0cfc-4201-8909-3c0d872282ad",  
      "name": "L4\_Multimodal Switch"  
    },  
    {  
      "parameters": {  
        "jsCode": "const items \= $input.all();\\nconst telegram\_id \= $('Command Router').item.json.telegram\_id;\\nconst portfolioData \= $('Calculate Portfolio Metrics').item.json;\\n\\n// Extract agent responses\\nconst buffettResponse \= items\[0\].json.output || items\[0\].json.text || 'Analysis unavailable';\\nconst dalioResponse \= items\[1\].json.output || items\[1\].json.text || 'Analysis unavailable';\\nconst woodResponse \= items\[2\].json.output || items\[2\].json.text || 'Analysis unavailable';\\nconst ackmanResponse \= items\[3\].json.output || items\[3\].json.text || 'Analysis unavailable';\\n\\n// Extract quantitative metrics from Quantitative Analysis node\\nconst quantData \= $('Quantitative Analysis1').first()?.json || {};\\nconst sharpeRatio \= quantData.sharpeRatio || 'N/A';\\nconst volatility \= quantData.volatility || 'N/A';\\nconst beta \= quantData.beta || 'N/A';\\nconst alpha \= quantData.alpha || 'N/A';\\nconst maxDrawdown \= quantData.maxDrawdown || 'N/A';\\nconst var95 \= quantData.var95 || 'N/A';\\nconst concentrationIndex \= quantData.concentrationIndex || 'N/A';\\n\\n// Build quantitative metrics section\\nconst quantMetrics \= \`📈 QUANTITATIVE METRICS\\n━━━━━━━━━━━━━━━━━━━\\n\\n• Sharpe Ratio: ${sharpeRatio}\\n• Volatility: ${volatility}\\n• Beta: ${beta}\\n• Alpha: ${alpha}\\n• Max Drawdown: ${maxDrawdown}\\n• VaR (95%): ${var95}\\n• Concentration Index: ${concentrationIndex}\`;\\n\\n// Format output\\nconst formattedMessage \= \`📊 PORTFOLIO ANALYSIS\\n━━━━━━━━━━━━━━━━━━━\\n\\n${portfolioData.portfolioSummary}\\n\\n${quantMetrics}\\n\\n━━━━━━━━━━━━━━━━━━━\\n👔 WARREN BUFFETT\\n\\n${buffettResponse}\\n\\n━━━━━━━━━━━━━━━━━━━\\n🌊 RAY DALIO\\n\\n${dalioResponse}\\n\\n━━━━━━━━━━━━━━━━━━━\\n🚀 CATHIE WOOD\\n\\n${woodResponse}\\n\\n━━━━━━━━━━━━━━━━━━━\\n🎯 BILL ACKMAN\\n\\n${ackmanResponse}\\n\\n━━━━━━━━━━━━━━━━━━━\\n💡 Use /risk for detailed risk metrics\`;\\n\\nreturn \[{\\n  json: {\\n    telegram\_id,\\n    message: formattedMessage\\n  }\\n}\];"  
      },  
      "id": "ac5f6964-5148-46a4-b2e4-29ce975c94ec",  
      "name": "L4\_Format Analysis Output",  
      "type": "n8n-nodes-base.code",  
      "typeVersion": 2,  
      "position": \[  
        704,  
        2496  
      \]  
    },  
    {  
      "parameters": {  
        "jsCode": "// 1\. ZUGRIFF AUF INVESTOR PROFIL DATEN\\nlet periodSettings \= \\"wöchentlich\\"; // Fallback\\ntry {\\n    const profileData \= $('Investor Profile4').first().json;\\n    if (profileData && profileData.Zeitraum) {\\n        periodSettings \= profileData.Zeitraum.toLowerCase();\\n    }\\n} catch (error) {\\n    console.log(\\"Konnte Investor Profil nicht lesen, nutze Fallback 'wöchentlich'\\");\\n}\\n\\n// 2\. DATUMS-BERECHNUNG\\nconst today \= new Date();\\nlet daysToGoBack \= 7; \\n\\nif (periodSettings.includes(\\"täglich\\") || periodSettings.includes(\\"daily\\")) {\\n    daysToGoBack \= 2; \\n} else if (periodSettings.includes(\\"monatlich\\") || periodSettings.includes(\\"monthly\\")) {\\n    daysToGoBack \= 32; \\n} else {\\n    daysToGoBack \= 7; \\n}\\n\\nconst pastDate \= new Date();\\npastDate.setDate(today.getDate() \- daysToGoBack);\\n\\nfunction formatDate(date) {\\n    const d \= new Date(date);\\n    let month \= '' \+ (d.getMonth() \+ 1);\\n    let day \= '' \+ d.getDate();\\n    const year \= d.getFullYear();\\n    if (month.length \< 2\) month \= '0' \+ month;\\n    if (day.length \< 2\) day \= '0' \+ day;\\n    return \[year, month, day\].join('-');\\n}\\nconst dateFrom \= formatDate(pastDate);\\nconst dateTo \= formatDate(today);\\n\\n// 3\. EXCHANGE MAPPING\\nconst exchangeMapping \= {\\n    \\"NYSE\\": \\"US\\", \\"NASDAQ\\": \\"US\\", \\"AMEX\\": \\"US\\", \\"TSX\\": \\"TO\\", \\"Toronto\\": \\"TO\\",\\n    \\"B3\\": \\"SA\\", \\"BMV\\": \\"MX\\", \\"Xetra\\": \\"F\\", \\"Frankfurt\\": \\"F\\", \\"LSE\\": \\"LSE\\",\\n    \\"London\\": \\"LSE\\", \\"SIX\\": \\"SW\\", \\"Euronext\\": \\"PA\\", \\"Paris\\": \\"PA\\", \\"Amsterdam\\": \\"AS\\",\\n    \\"Brüssel\\": \\"BR\\", \\"Mailand\\": \\"MI\\", \\"Madrid\\": \\"MC\\", \\"Wien\\": \\"VI\\", \\"Oslo\\": \\"OL\\",\\n    \\"Stockholm\\": \\"ST\\", \\"Kopenhagen\\": \\"CO\\", \\"Helsinki\\": \\"HE\\", \\"Istanbul\\": \\"IS\\",\\n    \\"ASX\\": \\"AU\\", \\"Tokyo\\": \\"T\\", \\"TSE\\": \\"T\\", \\"HKSE\\": \\"HK\\", \\"Hong Kong\\": \\"HK\\",\\n    \\"Shanghai\\": \\"SS\\", \\"Shenzhen\\": \\"SZ\\", \\"NSE\\": \\"NSE\\", \\"BSE\\": \\"BSE\\", \\"KOSPI\\": \\"KS\\",\\n    \\"SGX\\": \\"SG\\", \\"TWSE\\": \\"TW\\", \\"JSE\\": \\"JSE\\", \\"TASE\\": \\"TA\\", \\"Tadawul\\": \\"SR\\"\\n};\\n\\n// 4\. HAUPTSCHLEIFE: ITEMS AUFBEREITEN\\nconst itemsWithContext \= $input.all(); \\nconst correctedItems \= \[\];\\n\\nfor (const item of itemsWithContext) {\\n    const data \= item.json;\\n    const originalTicker \= data.Ticker;\\n    const boerse \= data.Börse; \\n    const kategorie \= data.Kategorie;\\n    \\n    // Safety Check\\n    if (\!originalTicker) {\\n        correctedItems.push(item);\\n        continue;\\n    }\\n\\n    let correctedTicker \= originalTicker;\\n\\n    // Ticker Logik\\n    if (kategorie \=== 'Rohstoffe' || originalTicker.includes('USD')) {\\n        correctedTicker \= originalTicker \+ '.FOREX'; \\n    } else if (boerse) {\\n        const cleanBoerse \= boerse.trim();\\n        const exchangeCode \= exchangeMapping\[cleanBoerse\] || exchangeMapping\[Object.keys(exchangeMapping).find(key \=\> key.toLowerCase() \=== cleanBoerse.toLowerCase())\];\\n        if (exchangeCode) {\\n            correctedTicker \= \`${originalTicker.trim()}.${exchangeCode}\`;\\n        } else {\\n            correctedTicker \= \`${originalTicker.trim()}.US\`; \\n        }\\n    } else {\\n        correctedTicker \= \`${originalTicker.trim()}.US\`;\\n    }\\n\\n    // Daten schreiben\\n    item.json.eodhd\_ticker \= correctedTicker;\\n    item.json.news\_date\_from \= dateFrom;\\n    item.json.news\_date\_to \= dateTo;\\n    \\n    // KEIN Portfolio Context mehr hier\\n\\n    correctedItems.push(item);\\n}\\n\\nreturn correctedItems;"  
      },  
      "type": "n8n-nodes-base.code",  
      "typeVersion": 2,  
      "position": \[  
        976,  
        2736  
      \],  
      "id": "9eb677a3-8ed4-4dcc-b3fa-a68144cbef94",  
      "name": "Adds Ticker & Custom Date Range2"  
    },  
    {  
      "parameters": {  
        "content": "\#\# Not correctly configured but adopted to EOD API\\nWe're set up in a workflow with Google Sheets. \\n\\n",  
        "height": 256,  
        "width": 512,  
        "color": 3  
      },  
      "type": "n8n-nodes-base.stickyNote",  
      "position": \[  
        576,  
        2640  
      \],  
      "typeVersion": 1,  
      "id": "45bd8624-a31a-4af7-af71-0b42bf81f46f",  
      "name": "Sticky Note16"  
    },  
    {  
      "parameters": {  
        "jsCode": "// 1\. Portfolio Ticker holen\\n// Wir holen alle Items aus dem Portfolio-Node\\nconst portfolioItems \= $('Adds Ticker & Custom Date Range2').all();\\n\\n// Wir erstellen eine einfache Liste der Ticker (z.B. \[\\"DGV2.F\\", \\"AAPL.US\\"\])\\n// WICHTIG: Wir nutzen 'eodhd\_ticker', genau wie du wolltest.\\nconst myPortfolioTickers \= portfolioItems\\n    .map(item \=\> item.json.eodhd\_ticker) \\n    .filter(ticker \=\> ticker); // Leere Einträge entfernen\\n\\n// 2\. Earnings Daten aus dem verschachtelten Input holen\\n// Auf deinem Screenshot sieht man: Das Item hat eine Property \\"earnings\\", die ein Array ist.\\nconst inputItem \= $input.first(); // Wir nehmen das erste (und wohl einzige) Input-Item\\n\\n// Sicherstellen, dass die Property 'earnings' existiert, sonst leeres Array\\nconst allEarnings \= inputItem.json.earnings || \[\];\\n\\n// 3\. Filtern\\n// Wir gehen durch die \\"inneren\\" Earnings und prüfen den \\"code\\"\\nconst matchedEarnings \= allEarnings.filter(earningItem \=\> {\\n    // Der Code aus der API (z.B. \\"092040.KQ\\" aus deinem Screenshot)\\n    const apiCode \= earningItem.code;\\n    \\n    // Wir prüfen, ob dieser Code EXAKT in deiner Portfolio-Liste ist\\n    return myPortfolioTickers.includes(apiCode);\\n});\\n\\n// 4\. Rückgabe für n8n formatieren\\n// n8n braucht immer Objekte in der Form { json: ... }\\nreturn matchedEarnings.map(match \=\> {\\n    return {\\n        json: match\\n    };\\n});"  
      },  
      "type": "n8n-nodes-base.code",  
      "typeVersion": 2,  
      "position": \[  
        800,  
        2752  
      \],  
      "id": "90495c1a-40c4-4684-827d-fc76ca1610f9",  
      "name": "L4\_Check Upcoming Earnings",  
      "alwaysOutputData": true  
    },  
    {  
      "parameters": {  
        "jsCode": "// Wir holen ALLE Items aus dem vorangegangenen News-Loop\\nconst newsItems \= $input.all();\\n\\n// Sicherheitscheck: Haben wir überhaupt Daten?\\nif (newsItems.length \=== 0\) {\\n    return { json: { message: \\"No news in this batch\\" } };\\n}\\n\\n// Speicher für die Gruppierung nach Ticker\\nconst stockGroups \= {};\\nconst seenHeadlines \= new Set(); // Globaler Filter für Duplikate (optional: pro Ticker)\\n\\n// Limit pro Aktie (damit nicht eine Aktie das Token-Limit sprengt)\\nconst MAX\_ARTICLES\_PER\_STOCK \= 15; \\n\\nfor (const item of newsItems) {\\n    const data \= item.json;\\n\\n    // Nur News verarbeiten, die auch Inhalt haben\\n    if (\!data.headline && \!data.summary) continue;\\n\\n    // \--- 1\. Ticker Identifikation \---\\n    // Wir nehmen den Ticker aus DEM JEWEILIGEN ITEM, nicht pauschal vom ersten\!\\n    const currentTicker \= data.stock\_ticker\_context || \\"Unbekannt\\";\\n    \\n    // Gruppe initialisieren, falls noch nicht vorhanden\\n    if (\!stockGroups\[currentTicker\]) {\\n        stockGroups\[currentTicker\] \= {\\n            stock\_ticker: currentTicker,\\n            portfolio\_context: data.portfolio\_context || \\"Kein Kontext\\", // Kontext aus dem Item retten\\n            news\_count: 0,\\n            news\_articles: \[\]\\n        };\\n    }\\n\\n    // \--- 2\. Limits Check \---\\n    if (stockGroups\[currentTicker\].news\_articles.length \>= MAX\_ARTICLES\_PER\_STOCK) continue;\\n\\n    // \--- 3\. Duplikate Filtern \---\\n    const headlineCheck \= (data.headline || \\"\\").trim().toLowerCase();\\n    if (seenHeadlines.has(headlineCheck)) continue; \\n    seenHeadlines.add(headlineCheck);\\n\\n    // \--- 4\. Symbole säubern \---\\n    let cleanSymbols \= \[\];\\n    if (data.symbols) {\\n        if (typeof data.symbols \=== 'string' && data.symbols.startsWith('\[')) {\\n            try {\\n                cleanSymbols \= JSON.parse(data.symbols);\\n            } catch (e) {\\n                cleanSymbols \= \[data.symbols\];\\n            }\\n        } else if (Array.isArray(data.symbols)) {\\n            cleanSymbols \= data.symbols;\\n        } else {\\n            cleanSymbols \= \[data.symbols\];\\n        }\\n    }\\n\\n    // \--- 5\. Zur Ticker-spezifischen Liste hinzufügen \---\\n    stockGroups\[currentTicker\].news\_articles.push({\\n        headline: data.headline,\\n        date: data.date,\\n        sentiment: data.Sentiment, \\n        url: data.url,\\n        summary: data.summary,\\n        mentioned\_symbols: cleanSymbols\\n    });\\n}\\n\\n// Ergebnis-Array erstellen\\nconst finalOutput \= \[\];\\n\\n// Durch alle Gruppen gehen und finalisieren\\nfor (const ticker in stockGroups) {\\n    const group \= stockGroups\[ticker\];\\n    group.news\_count \= group.news\_articles.length;\\n    \\n    // Nur Aktien zurückgeben, die auch wirklich News gefunden haben (optional)\\n    if (group.news\_count \> 0\) {\\n        finalOutput.push({ json: group });\\n    }\\n}\\n\\nreturn finalOutput;"  
      },  
      "type": "n8n-nodes-base.code",  
      "typeVersion": 2,  
      "position": \[  
        624,  
        2752  
      \],  
      "id": "bffae5a5-f996-4966-bd1b-e5cfbdbfee17",  
      "name": "L4\_Batches News"  
    }  
  \],  
  "connections": {  
    "L4\_Parse Portfolio Input": {  
      "main": \[  
        \[\]  
      \]  
    },  
    "L4\_Format Analysis Output": {  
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
