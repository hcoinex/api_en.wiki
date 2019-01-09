   Official Documentation for the Hcoin APIs and Streams ([简体中文版](https://github.com/hcoinex/api/wiki/HCoin%E4%BA%A4%E6%98%93%E6%89%80%E5%AE%98%E6%96%B9API%E6%96%87%E6%A1%A3))

* <a href="#jieshao">Introduction</a>
* <a href="#start">Getting Started</a>
* <a href="#spot">Spot API Reference</a>
* <a href="#spotapi">Spot Market API</a>   
   + <a href="#api1">1.hcoin currency quotes</a>   
   + <a href="#api2">2.the depth of the hcoin currency market</a>   
   + <a href="#api3">3.hcoin currency transaction information </a>   
   + <a href="#api4">4.the coin-to-kline data of hcoin</a>   
   + <a href="#api5">5.transaction currency pair information</a>
   + <a href="#api6">6.hcoinToken circulation and destruction</a>   

# <a name="jieshao">Introduction</a>

Welcome to Hcoin API document for developers.

This document provides instructions on how to use APIs related to market information.

Market API provides market data that are accessible to the public. 

# <a name="start">Getting Started</a>

REST, a.k.a Respresntational State Transfer, is an architectural style that defines a set of constraints and properties based on HTTP. REST is known for its clear structure, readability, standardization and scalability. Its advantages are as follows:
   + Each URL represents one web resource in RESTful architecture;
   + Acting as a representation of resources between client and server;
   + Client is enabled to operate server-side resources with 4 HTTP requests - representational state transfer.


# <a name="spot">Spot API Reference</a>

## <a name="spotapi">Spot Market API</a>


### <a name="api1">1. Get hcoin currency quotes</a>
**/api/oms/v1/common/tickers**

HTTP Request  
```
       # Request
       GET  https://www.hcoin.com/api/oms/v1/common/tickers	
```
		
```
        # Response
	{
		"date":"1410431279",
		ticker: [
			{
				symbol: "eth_btc",
				buy: "0.0705",
				high: "0.07164215",
				last: "0.07059800",
				low: "0.06913527",
				sell: "0.0707",
				vol: "7044.12905226",
				change: "3.5"
			},
			{
				symbol: "ada_usdt",
				buy: "0.1319",
				high: "0.13620000",
				last: "0.13210000",
				low: "0.11380000",
				sell: "0.1324",
				vol: "72907962.72000000",
				change: "-13.5"
			}
		]
	}
```
	
#### Return value description	
	
	
  | Field| Description  |
  | :----- | :-----|
  | date| time when returning data |
  | symbol|  trading pair |
  | buy|  best bid price |
  | high|  24 hour high |
  | last|  last traded price |
  | low|  24 hour low |
  | sell|  best ask price |
  | vol|  24 hour trading volume of the base currency |
  | change|  quote change|

### <a name="api2">2. Get the depth of the hcoin currency market</a>

**/api/oms/v1/common/depth?symbol=&lt;symbol&gt;**

HTTP Request

```
        # Request
        GET https://www.hcoin.com/api/oms/v1/common/depth?symbol=btc_usdt
```
```
        # Response
	{
		"asks": [
			[0.07110844,2.530496],
			[0.07105606,1.08948],
			[0.07103762,1.565339]
		],
		"bids": [
			[0.07049902,1.276972],
			[0.07049802,1.562819],
			[0.07047939,0.42464]
		]
	}
```

#### Request parameter
	
  | Name  | Type  | Required  | Description  |
  | :----- | :-----| :-----| :-----|
  | symbol| String| Yes| trading pair. e.g.eth_btc|
  | size| Integer| No| number of returned.  200 is max limit of value|

	
#### Return value description
	
	
  | Field| Description  |
  | :----- | :-----|
  | asks | depth of sellers |
  | bids |  depth of buyers |


### <a name="api3">3. Get hcoin currency transaction information  </a>

**/api/oms/v1/ac/trades?symbol=&lt;symbol&gt;&since=&lt;since&gt;**

HTTP Request

```
       # Request
       GET https://www.hcoin.com/api/oms/v1/ac/trades?symbol=btc_usdt&since=1378088
```	
	
```
        # Response
	[
		{
			date: "1530346361",
			date_ms: "1530346361913",
			price: 0.1324,
			amount: 5656,
			tid: "1378097",
			type: "buy"
		},
		{
			date: "1530346390",
			date_ms: "1530346390372",
			price: 0.1324,
			amount: 10817,
			tid: "1378101",
			type: "buy"
		},
		{
			date: "1530346398",
			date_ms: "1530346398661",
			price: 0.1324,
			amount: 1876,
			tid: "1378104",
			type: "buy"
		}
	]
```


#### Request parameter
	
|Name|	Type|	Required|	Description|
| :----- | :-----   | :-----    | :-----   |
|symbol|	String|	Yes|	trading pair. e.g.:ltc_btc|
|since|	Long|	No|	the returned data does not include the current tid value, and returns up to 60 data|
 	
#### Return value description

	
  | Field | Description  |
  | :----- | :-----|
  | date| trade date |
  | date_ms|  trade time  |
  | price|  trade price |
  | amount|  trade amount |
  | tid|  transaction number |
  | type|  type of operation. e.g.buy/sell |
	

### <a name="api4">4.  Get the coin-to-kline data of hcoin </a>

**/api/oms/v1/ac/kline?type=&lt;type&gt;&symbol=&lt;symbol&gt;&size=&lt;size&gt;**


Http Request

```
   # Request 
   GET  https://www.hcoin.com/api/oms/v1/ac/kline?type=15min&symbol=btc_usdt&size=1000
```
       	
```
   # Response
   [
       [
           1532655360000,
           2339.11,
           2383.15,
           2322,
           2369.85,
           83850.06
       ],
       [
          1532655300000,
          2370.16,
          2380,
          2352,
          2367.37,
          17259.83
       ] 
   ]
```
	


	
#### Request parameter
	

|Name|Type|Required|Description|
| :----- | :-----   | :-----    | :-----   |
|type|	String|	Yes|	K line time type（1min,3min,5min,15min,30min,1hour,2hour,4hour,6hour,12hour,day,3day,week）|
|symbol|	String|	Yes| trading pair. e.g.btc_usdt|
|size|	int|	No|	number of returned|

#### Return value description(from the top down)

  | Field| Description  |
  | :-----| :-----|
  | time stamps| 1532655300000 |
  | open price| 2370.16  |
  | high price| 2380 |
  | low price| 2352 |
  | close price |  2367.37 |
  | volume| 17259.83  |
	

### <a name="api5">5. transaction currency pair information </a>

**/api/oms/v1/ac/exchangeInfo**

HTTP Request

```
    # Request
    GET  https://www.hcoin.com/api/oms/v1/ac/exchangeInfo
```
       
```
    # Response
    [
       {
          "symbol":"btc_usdt",
          "status":"trading",
          "baseAsset":"btc",
          "baseAssetPrecision":8,
          "quoteAsset":"usdt",
          "quoteAssetPrecision":8
      },
      {
          "symbol":"eth_usdt",
          "status":"trading",
          "baseAsset":"eth",
          "baseAssetPrecision":8,
          "quoteAsset":"usdt",
          "quoteAssetPrecision":8
      },
      {
          "symbol":"eos_usdt",
          "status":"trading",
          "baseAsset":"eos",
          "baseAssetPrecision":8,
          "quoteAsset":"usdt",
          "quoteAssetPrecision":8
      }
   ]	
```
       
#### Return value description


	
  | Field | Description  |
  | :----- | :-----|
  | symbol| tradeing pair |
  | status|  always 'trading'  |
  | baseAsset| base currency  |
  | baseAssetPrecision| percision of base currency  |
  | quoteAsset|  quote currency |
  | quoteAssetPrecision|  percision of quote currency |
	

### <a name="api6">6. Get hcoinToken circulation and destruction   </a> 

 **/api/oms/v1/common/count**

HTTP Request

```
  # Request	
  GET https://www.hcoin.com/api/oms/v1/common/count

```
		
```
  # Response
  {
      "circulation_num":9141279013,   
      "destroy_num":1568440,          
      "hold_num":4513,        	    
      "total_num":166210984           
      "total_supply":16000000000      
  }	
```


       
#### Return value description

	
  | Field | Description  |
  | :----- | :-----|
  | circulation_num| the amount of HCOIN currency in circulation |
  | destroy_num|  The destruction amount of HCOIN currency in the last day|
  | hold_num| The number of holding |
  | total_num| the amount of HCOIN currency in destroyed  |
  | total_supply|  the total amount of HCOIN currency |
