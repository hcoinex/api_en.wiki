### 1. Get /api/oms/v1/common/tickers    Get hcoin currency quotes

Example	
**Get** https://www.hcoin.com/api/oms/v1/common/tickers	

		
```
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
	
```
	date: time when returning data
	symbol: trading pair
	buy: best bid price
	high: 24 hour high
	last: last traded price
	low: 24 hour low
	sell: best ask price
	vol: 24 hour trading volume of the base currency
	change: quote change
```

### 2. Get /api/oms/v1/common/depth   Get the depth of the hcoin currency market

Example	
**Get** https://www.hcoin.com/api/oms/v1/common/depth?symbol=btc_usdt
	
```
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
  | symbol| String| Yes| eth_btc|
  | size| Integer| No| value: 1-200|

	
#### Return value description	
	
```
    asks : ask depth
    bids : bid depth
```
	

### 3. Get /api/oms/v1/ac/trades   Get hcoin currency transaction information  

Example	
**Get** https://www.hcoin.com/api/oms/v1/ac/trades?symbol=btc_usdt&since=1378088
	
	
```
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
|symbol|	String|	Yes|	ltc_btc|
|since|	Long|	No|	the returned data does not include the current tid value, and returns up to 60 data|
 	
#### Return value description
	
```
	date: trade date
	date_ms: trade time
	price: trade price
	amount: trade amount
	tid: transaction number
	type: buy/sell
```
	

### 4.  Get /api/oms/v1/ac/kline   Get the coin-to-k line data of hcoin 

Example	
**Get**  https://www.hcoin.com/api/oms/v1/ac/kline?type=15min&symbol=btc_usdt&size=1000
       	
```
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
	
#### Return value description
	
```
[
      1532655300000,  time stamps
      2370.16, open price
      2380, high price
      2352, low price
      2367.37, close price 
      17259.83 volume
]
```
	
#### Request parameter
	

|Name|Type|Required|Description|
| :----- | :-----   | :-----    | :-----   |
|type|	String|	Yes|	K line time type（1min,3min,5min,15min,30min,1hour,2hour,4hour,6hour,12hour,day,3day,week）|
|symbol|	String|	Yes|	btc_usdt|
|size|	int|	No|	Number of returned|


### 5. Get /api/oms/v1/ac/exchangeInfo   Get transaction currency pair information 

Example	
**Get**  https://www.hcoin.com/api/oms/v1/ac/exchangeInfo
       
```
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
	
```
{
        "symbol":"eos_usdt",      //trading pair
        "status":"trading",      //always trading
        "baseAsset":"eos",       
        "baseAssetPrecision":8,  
        "quoteAsset":"usdt",     
        "quoteAssetPrecision":8  
}
```

### 6.  Get /api/oms/v1/common/count   Get hcoinToken circulation and destruction    
Example	
**Get** https://www.hcoin.com/api/oms/v1/common/count

		
```
{
    "circulation_num":9141279013,   
    "destroy_num":1568440,          
    "hold_num":4513,        	    
    "total_num":166210984           
    "total_supply":16000000000      
}	
```