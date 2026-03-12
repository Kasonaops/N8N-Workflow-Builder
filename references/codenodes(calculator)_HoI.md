{  
  "nodes": \[  
    {  
      "parameters": {  
        "content": "\#\# The Tools / Calculators \\nThose drive the skillset and quality of our Head of Investment because this enables us to solve math and logic challenges in a reliable / deterministic way\\n",  
        "height": 672,  
        "width": 560  
      },  
      "type": "n8n-nodes-base.stickyNote",  
      "position": \[  
        \-112,  
        2048  
      \],  
      "typeVersion": 1,  
      "id": "dfaf41b1-0056-4572-bef5-bba3fbaa5de7",  
      "name": "Sticky Note2"  
    },  
    {  
      "parameters": {  
        "jsCode": "// Get market data from previous node\\nconst marketData \= $input.first().json;\\nconst portfolio \= marketData.portfolio;\\nconst stockPrices \= marketData.stockPrices || {};\\nconst cryptoPrices \= marketData.cryptoPrices || {};\\nconst commodityPrices \= marketData.commodityPrices || {};\\nconst internationalPrices \= marketData.internationalPrices || {};\\nconst telegram\_id \= marketData.telegram\_id;\\n\\n// Combine all price data\\nconst allPrices \= { ...stockPrices, ...cryptoPrices, ...commodityPrices, ...internationalPrices };\\n\\n// Calculate portfolio metrics\\nlet totalValue \= 0;\\nlet weightedReturns \= 0;\\nlet portfolioPositions \= \[\];\\n\\nfor (const holding of portfolio) {\\n  const priceData \= allPrices\[holding.symbol\];\\n  if (priceData) {\\n    const value \= holding.quantity \* priceData.price;\\n    totalValue \+= value;\\n    portfolioPositions.push({\\n      symbol: holding.symbol,\\n      quantity: holding.quantity,\\n      price: priceData.price,\\n      value: value,\\n      dailyReturn: parseFloat(priceData.changePercent) || 0\\n    });\\n  }\\n}\\n\\n// Calculate position weights and weighted returns\\nfor (const position of portfolioPositions) {\\n  position.weight \= (position.value / totalValue) \* 100;\\n  weightedReturns \+= (position.dailyReturn \* position.weight / 100);\\n}\\n\\n// 1\. CONCENTRATION METRICS\\nconst sortedWeights \= portfolioPositions.map(p \=\> p.weight).sort((a, b) \=\> b \- a);\\nconst top3Concentration \= sortedWeights.slice(0, 3).reduce((sum, w) \=\> sum \+ w, 0);\\nconst herfindahlIndex \= sortedWeights.reduce((sum, w) \=\> sum \+ Math.pow(w / 100, 2), 0);\\n\\n// 2\. VOLATILITY ESTIMATION (simplified using daily returns)\\nconst returns \= portfolioPositions.map(p \=\> p.dailyReturn);\\nconst avgReturn \= returns.reduce((sum, r) \=\> sum \+ r, 0\) / returns.length;\\nconst variance \= returns.reduce((sum, r) \=\> sum \+ Math.pow(r \- avgReturn, 2), 0\) / returns.length;\\nconst dailyVolatility \= Math.sqrt(variance);\\nconst annualizedVolatility \= dailyVolatility \* Math.sqrt(252); // 252 trading days\\n\\n// 3\. SHARPE RATIO (assuming 4% risk-free rate)\\nconst riskFreeRate \= 4.0;\\nconst excessReturn \= weightedReturns \- (riskFreeRate / 252); // Daily risk-free rate\\nconst sharpeRatio \= annualizedVolatility \> 0 ? (excessReturn \* Math.sqrt(252)) / annualizedVolatility : 0;\\n\\n// 4\. VALUE AT RISK (VaR) \- 95% confidence, 1-day horizon\\nconst zScore95 \= 1.645; // 95% confidence\\nconst valueAtRisk \= totalValue \* dailyVolatility \* zScore95;\\nconst varPercentage \= (valueAtRisk / totalValue) \* 100;\\n\\n// 5\. MAXIMUM DRAWDOWN ESTIMATION (using current daily changes)\\nconst negativeReturns \= returns.filter(r \=\> r \< 0);\\nconst maxDailyLoss \= negativeReturns.length \> 0 ? Math.min(...negativeReturns) : 0;\\nconst estimatedMaxDrawdown \= maxDailyLoss \* 1.5; // Rough estimate\\n\\n// 6\. BETA & ALPHA (simplified \- using average market return as proxy)\\nconst marketReturn \= 0.10; // Assume 10% annual market return\\nconst portfolioAnnualReturn \= weightedReturns \* 252;\\nconst beta \= annualizedVolatility / 15; // Rough estimate using 15% market volatility\\nconst alpha \= portfolioAnnualReturn \- (riskFreeRate \+ beta \* (marketReturn \- riskFreeRate));\\n\\n// 7\. MOMENTUM INDICATORS\\nconst positiveReturns \= returns.filter(r \=\> r \> 0).length;\\nconst momentumScore \= (positiveReturns / returns.length) \* 100;\\nconst avgPositiveReturn \= returns.filter(r \=\> r \> 0).reduce((sum, r) \=\> sum \+ r, 0\) / positiveReturns || 0;\\nconst avgNegativeReturn \= returns.filter(r \=\> r \< 0).reduce((sum, r) \=\> sum \+ r, 0\) / negativeReturns.length || 0;\\nconst winLossRatio \= avgNegativeReturn \!== 0 ? Math.abs(avgPositiveReturn / avgNegativeReturn) : 0;\\n\\n// 8\. CORRELATION MATRIX (simplified pairwise)\\nconst correlationPairs \= \[\];\\nfor (let i \= 0; i \< portfolioPositions.length; i++) {\\n  for (let j \= i \+ 1; j \< portfolioPositions.length; j++) {\\n    const pos1 \= portfolioPositions\[i\];\\n    const pos2 \= portfolioPositions\[j\];\\n    // Simplified correlation based on return direction\\n    const correlation \= (pos1.dailyReturn \* pos2.dailyReturn \> 0\) ? 0.7 : \-0.3;\\n    correlationPairs.push({\\n      pair: \`${pos1.symbol}-${pos2.symbol}\`,\\n      correlation: correlation.toFixed(2)\\n    });\\n  }\\n}\\n\\n// 9\. RISK-ADJUSTED METRICS\\nconst sortinoRatio \= dailyVolatility \> 0 ? (excessReturn \* Math.sqrt(252)) / (Math.abs(avgNegativeReturn) \* Math.sqrt(252)) : 0;\\nconst calmarRatio \= estimatedMaxDrawdown \!== 0 ? portfolioAnnualReturn / Math.abs(estimatedMaxDrawdown) : 0;\\n\\n// Format quantitative analysis report\\nconst quantReport \= \`📊 QUANTITATIVE ANALYSIS\\n━━━━━━━━━━━━━━━━━━━━━━━━\\n\\n💰 PORTFOLIO VALUE: $${totalValue.toFixed(2)}\\n📈 Daily Return: ${weightedReturns.toFixed(2)}%\\n📊 Annualized Return: ${portfolioAnnualReturn.toFixed(2)}%\\n\\n━━━━━━━━━━━━━━━━━━━━━━━━\\n⚡ RISK METRICS\\n\\n• Volatility (Annual): ${annualizedVolatility.toFixed(2)}%\\n• Sharpe Ratio: ${sharpeRatio.toFixed(2)}\\n• Sortino Ratio: ${sortinoRatio.toFixed(2)}\\n• Beta: ${beta.toFixed(2)}\\n• Alpha: ${alpha.toFixed(2)}%\\n\\n━━━━━━━━━━━━━━━━━━━━━━━━\\n📉 DOWNSIDE RISK\\n\\n• Value at Risk (95%): $${valueAtRisk.toFixed(2)} (${varPercentage.toFixed(2)}%)\\n• Est. Max Drawdown: ${estimatedMaxDrawdown.toFixed(2)}%\\n• Calmar Ratio: ${calmarRatio.toFixed(2)}\\n\\n━━━━━━━━━━━━━━━━━━━━━━━━\\n🎯 CONCENTRATION\\n\\n• Top 3 Holdings: ${top3Concentration.toFixed(1)}%\\n• Herfindahl Index: ${herfindahlIndex.toFixed(3)}\\n• Diversification: ${herfindahlIndex \< 0.15 ? 'Well Diversified' : herfindahlIndex \< 0.25 ? 'Moderate' : 'Concentrated'}\\n\\n━━━━━━━━━━━━━━━━━━━━━━━━\\n📈 MOMENTUM\\n\\n• Momentum Score: ${momentumScore.toFixed(1)}%\\n• Win/Loss Ratio: ${winLossRatio.toFixed(2)}\\n• Avg Win: ${avgPositiveReturn.toFixed(2)}%\\n• Avg Loss: ${avgNegativeReturn.toFixed(2)}%\\n\\n━━━━━━━━━━━━━━━━━━━━━━━━\\n📊 POSITION BREAKDOWN\\n\\n${portfolioPositions.map(p \=\> \`• ${p.symbol}: ${p.weight.toFixed(1)}% ($${p.value.toFixed(2)})\`).join('\\\\n')}\\n\\n━━━━━━━━━━━━━━━━━━━━━━━━\\n🔗 TOP CORRELATIONS\\n\\n${correlationPairs.slice(0, 5).map(c \=\> \`• ${c.pair}: ${c.correlation}\`).join('\\\\n')}\`;\\n\\n// Create enhanced market context with quantitative metrics\\nconst enhancedMarketContext \= \`${marketData.marketContext}\\\\n\\\\n${quantReport}\`;\\n\\nreturn {\\n  json: {\\n    telegram\_id,\\n    portfolio,\\n    marketContext: enhancedMarketContext,\\n    quantitativeMetrics: {\\n      totalValue,\\n      dailyReturn: weightedReturns,\\n      annualizedReturn: portfolioAnnualReturn,\\n      annualizedVolatility,\\n      sharpeRatio,\\n      sortinoRatio,\\n      beta,\\n      alpha,\\n      valueAtRisk,\\n      varPercentage,\\n      maxDrawdown: estimatedMaxDrawdown,\\n      calmarRatio,\\n      top3Concentration,\\n      herfindahlIndex,\\n      momentumScore,\\n      winLossRatio,\\n      portfolioPositions,\\n      correlationPairs\\n    },\\n    quantReport\\n  }\\n};"  
      },  
      "id": "a691d819-e6ec-4603-9051-2bc1ed136492",  
      "name": "L2\_Quant\_Analysis",  
      "type": "n8n-nodes-base.code",  
      "typeVersion": 2,  
      "position": \[  
        80,  
        2176  
      \]  
    },  
    {  
      "parameters": {  
        "jsCode": "const portfolio \= $input.all().map(item \=\> item.json);\\nconst telegram\_id \= $('Command Router').item.json.telegram\_id;\\n\\nif (portfolio.length \=== 0\) {\\n  return \[{\\n    json: {\\n      telegram\_id,\\n      riskMessage: '⚠️ No portfolio found. Use /portfolio to add holdings first.'\\n    }\\n  }\];\\n}\\n\\n// Calculate concentration risk\\nconst totalPositions \= portfolio.length;\\nconst largePositions \= portfolio.filter(p \=\> p.quantity \> 10).length;\\n\\n// Diversification score (simple: based on number of positions)\\nlet diversificationScore \= Math.min(10, totalPositions);\\n\\n// Risk level\\nlet riskLevel \= 'LOW';\\nif (totalPositions \< 3\) riskLevel \= 'HIGH';\\nelse if (totalPositions \< 6\) riskLevel \= 'MODERATE';\\n\\n// Asset type analysis\\nconst cryptoSymbols \= \['BTC', 'ETH', 'BNB', 'SOL', 'ADA', 'XRP', 'DOGE'\];\\nconst commoditySymbols \= \['GOLD', 'SILVER', 'OIL', 'GAS', 'COPPER', 'PLATINUM', 'PALLADIUM', 'WHEAT', 'CORN', 'SOYBEAN'\];\\n\\nconst cryptoCount \= portfolio.filter(p \=\> cryptoSymbols.includes(p.symbol)).length;\\nconst stockCount \= portfolio.filter(p \=\> \!cryptoSymbols.includes(p.symbol) && \!commoditySymbols.includes(p.symbol)).length;\\nconst commodityCount \= portfolio.filter(p \=\> commoditySymbols.includes(p.symbol)).length;\\n\\nconst riskMessage \= \`⚠️ RISK ASSESSMENT\\n━━━━━━━━━━━━━━━━━━━\\n\\n🎯 Risk Level: ${riskLevel}\\n📊 Diversification Score: ${diversificationScore}/10\\n\\n📈 Portfolio Breakdown:\\n• Stocks: ${stockCount} positions\\n• Crypto: ${cryptoCount} positions\\n• Commodities: ${commodityCount} positions\\n\\n⚡ Risk Factors:\\n• Total Positions: ${totalPositions}\\n• Concentration: ${largePositions} large positions\\n• Asset Classes: ${\[stockCount \> 0 ? 'Stocks' : null, cryptoCount \> 0 ? 'Crypto' : null, commodityCount \> 0 ? 'Commodities' : null\].filter(Boolean).join(', ')}\\n\\n💡 Recommendations:\\n${totalPositions \< 5 ? '- Consider adding more positions for diversification\\\\n' : ''}${cryptoCount \> stockCount \+ commodityCount ? '- High crypto exposure \- consider rebalancing\\\\n' : ''}${commodityCount \=== 0 ? '- Add commodities for inflation hedge\\\\n' : ''}\\n\\nUse /analyze for detailed AI insights\`;\\n\\nreturn \[{\\n  json: {\\n    telegram\_id,\\n    riskMessage\\n  }\\n}\];"  
      },  
      "id": "dd5e610f-59a6-4267-a06b-6de45f4134aa",  
      "name": "L3\_Calc\_Risk\_Metrics",  
      "type": "n8n-nodes-base.code",  
      "typeVersion": 2,  
      "position": \[  
        176,  
        2336  
      \]  
    },  
    {  
      "parameters": {  
        "jsCode": "const portfolio \= $input.all().map(item \=\> item.json);\\nconst telegram\_id \= $('Command Router').item.json.telegram\_id;\\n\\n// Calculate metrics\\nconst totalPositions \= portfolio.length;\\nconst symbols \= portfolio.map(p \=\> p.symbol).join(', ');\\nconst quantities \= portfolio.map(p \=\> \`${p.symbol}: ${p.quantity}\`).join(', ');\\n\\n// Asset classification\\nconst cryptoSymbols \= \['BTC', 'ETH', 'BNB', 'SOL', 'ADA', 'XRP', 'DOGE'\];\\nconst commoditySymbols \= \['GOLD', 'SILVER', 'OIL', 'GAS', 'COPPER', 'PLATINUM', 'PALLADIUM', 'WHEAT', 'CORN', 'SOYBEAN'\];\\n\\nconst assetTypes \= portfolio.map(p \=\> {\\n  if (cryptoSymbols.includes(p.symbol)) return 'crypto';\\n  if (commoditySymbols.includes(p.symbol)) return 'commodity';\\n  return 'stock';\\n});\\n\\nconst cryptoCount \= assetTypes.filter(t \=\> t \=== 'crypto').length;\\nconst stockCount \= assetTypes.filter(t \=\> t \=== 'stock').length;\\nconst commodityCount \= assetTypes.filter(t \=\> t \=== 'commodity').length;\\n\\nconst portfolioSummary \= \`Portfolio: ${totalPositions} positions\\\\nAssets: ${symbols}\\\\nBreakdown: ${stockCount} stocks, ${cryptoCount} crypto, ${commodityCount} commodities\\\\nQuantities: ${quantities}\`;\\n\\nreturn \[{\\n  json: {\\n    telegram\_id,\\n    portfolio,\\n    portfolioSummary,\\n    totalPositions,\\n    chatInput: \`Analyze this portfolio:\\\\n${portfolioSummary}\`\\n  }\\n}\];"  
      },  
      "id": "092fe31b-0684-4512-8de0-b7722cf274d8",  
      "name": "L3\_Calc\_Port\_Metrics",  
      "type": "n8n-nodes-base.code",  
      "typeVersion": 2,  
      "position": \[  
        \-48,  
        2336  
      \]  
    },  
    {  
      "parameters": {  
        "jsCode": "import yfinance as yf\\nimport numpy as np\\n\\ndef calculate\_dcf(ticker, growth\_rate=0.05, discount\_rate=0.10, years=5):\\n    \\"\\"\\"\\n    Führt eine vereinfachte DCF-Analyse für eine Aktie durch.\\n    \\n    Args:\\n        ticker (str): Das Aktiensymbol (z.B. \\"AAPL\\").\\n        growth\_rate (float): Erwartetes Wachstum des Free Cash Flow.\\n        discount\_rate (float): Abzinsungsfaktor (WACC).\\n        years (int): Prognosezeitraum.\\n        \\n    Returns:\\n        dict: Fair Value pro Aktie und Details.\\n    \\"\\"\\"\\n    \# 1\. Daten holen\\n    stock \= yf.Ticker(ticker)\\n    info \= stock.info\\n    \\n    \# Free Cash Flow (FCF) abrufen (oft der letzte verfügbare Wert)\\n    try:\\n        fcf \= info.get('freeCashflow')\\n        shares\_outstanding \= info.get('sharesOutstanding')\\n        \\n        if not fcf or not shares\_outstanding:\\n            return \\"Daten für FCF oder Aktienanzahl nicht gefunden.\\"\\n            \\n    except Exception as e:\\n        return f\\"Fehler beim Datenabruf: {e}\\"\\n\\n    \# 2\. Prognose der zukünftigen Cashflows\\n    future\_cash\_flows \= \[\]\\n    for i in range(1, years \+ 1):\\n        fcf\_projected \= fcf \* ((1 \+ growth\_rate) \*\* i)\\n        \# Abzinsen auf den heutigen Wert\\n        discounted\_fcf \= fcf\_projected / ((1 \+ discount\_rate) \*\* i)\\n        future\_cash\_flows.append(discounted\_fcf)\\n\\n    \# 3\. Terminal Value (Ewige Rente) berechnen\\n    \# Annahme: Ewiges Wachstum von 2.5% (konservativ)\\n    perpetual\_growth \= 0.025\\n    terminal\_value \= (fcf \* ((1 \+ growth\_rate) \*\* years) \* (1 \+ perpetual\_growth)) / (discount\_rate \- perpetual\_growth)\\n    discounted\_terminal\_value \= terminal\_value / ((1 \+ discount\_rate) \*\* years)\\n\\n    \# 4\. Summe bilden (Enterprise Value)\\n    total\_dcf\_value \= sum(future\_cash\_flows) \+ discounted\_terminal\_value\\n    \\n    \# 5\. Fair Value pro Aktie\\n    fair\_value\_per\_share \= total\_dcf\_value / shares\_outstanding\\n    current\_price \= info.get('currentPrice')\\n\\n    return {\\n        \\"Ticker\\": ticker,\\n        \\"Current Price\\": current\_price,\\n        \\"Fair Value (DCF)\\": round(fair\_value\_per\_share, 2),\\n        \\"Undervalued\\": fair\_value\_per\_share \> current\_price,\\n        \\"Margin of Safety\\": f\\"{round(((fair\_value\_per\_share \- current\_price) / fair\_value\_per\_share) \* 100, 1)}%\\"\\n    }\\n\\n\# Testlauf\\nprint(calculate\_dcf(\\"MSFT\\", growth\_rate=0.12, discount\_rate=0.09))"  
      },  
      "id": "07959885-b6c5-4c53-a6d9-e29c80970e40",  
      "name": "L3\_Calc\_DCF",  
      "type": "n8n-nodes-base.code",  
      "typeVersion": 2,  
      "position": \[  
        \-48,  
        2512  
      \]  
    }  
  \],  
  "connections": {},  
  "pinData": {},  
  "meta": {  
    "templateCredsSetupCompleted": true,  
    "instanceId": "[enter Instance ID]"  
  }  
}  
