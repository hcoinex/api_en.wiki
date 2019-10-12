   Official Documentation for the Hcoin APIs and Streams 

* <a href="#jieshao">Introduction</a>
* <a href="#start">Getting Started</a>
* <a href="#api">API Reference</a>
   + <a href="#api0">ENDPOINT summary</a>
   + <a href="#api1">ENDPOINT 2 assets</a>   
   + <a href="#api2">ENDPOINT 3 ticker</a>   
   + <a href="#api3">ENDPOINT 4 orderbook</a>   
   + <a href="#api4">ENDPOINT 5 trades</a>  


# <a name="jieshao">Introduction</a>
Welcome to Hcoin API document for developers.

This document provides instructions on how to use APIs related to market, order information.


# <a name="start">Getting Started</a>
REST, a.k.a Respresntational State Transfer, is an architectural style that defines a set of constraints and properties based on HTTP. REST is known for its clear structure, readability, standardization and scalability. Its advantages are as follows:

* Each URL represents one web resource in RESTful architecture;
* Acting as a representation of resources between client and server;
* Client is enabled to operate server-side resources with 4 HTTP requests - representational state transfer.

## <a name="api">API Reference</a>

### <a name="api0">ENDPOINT summary</a>

**Get /api/oms/v1/cmc/summary**

**Overview of market data for all tickers**

Sample Get https://www.hcoin.com/api/oms/v1/cmc/summary

#### 
```json

{
    "data": {
	"BTC_USDT": {
                "percentChange": "-0.0016",
                "high24hr": "8402.83",
                "last": "8330.77",
                "highestBid": "8329.66",
                "id": "1570865712",
                "quoteVolume": "291758144.2475",
                "baseVolume": "35021.75",
                "isFrozen": "1",
                "lowestAsk": "8331.08",
                "low24hr": "8228.61"
         }
    },
    "coins": {
  	"BTC": {
  		"name":"Bitcoin",
  		"deposit":"ON",
  		"withdraw":"ON"
  	 }
    }
}

```


###
Summary response descriptions

| Name  | Type  | Status | Description |
| :------------ |:---------------:| -----:|  -----|
| id      | string | Recommended | Unique ID of kline|
| last  | decimal | Recommended | last traded price|
|high24hr  | decimal | Recommended | 24 hour high |
|low24hr  | decimal | Recommended | 24 hour low|
|highestBid  | decimal | Recommended | best bid price |
|lowestAsk  | decimal | Recommended | best ask price|
|quoteVolume  | decimal | Recommended | 24 hour quote volume of the base currency |
|baseVolume  | decimal | Recommended | 24 hour base volume of the base currency |
|percentChange  | decimal | Recommended | Percentage of increase |
|isFrozen  | int | Recommended | Indicates if the market is currently enabled (1) or disabled (0). |

| Name  | Type  | Status | Description |
| :------------ |:---------------:| -----:|  -----|
| name      | string | Recommended | Name of cryptocurrency|
| deposit  | string | Recommended |Identifies whether deposits  are enabled or disabled.|
|withdraw  | string | Recommended | Identifies whether withdraws are enabled or disabled.|

### <a name="api1">ENDPOINT 1</a>

**Get /api/oms/v1/cmc/assets**

**The assets endpoint is to provide a detailed summary for each currency available on the exchange**

Sample Get https://www.hcoin.com/api/oms/v1/cmc/assets

#### 
```json
{  
   "BTC":{  
      "name":"bitcoin",
      "unified_cryptoasset_id" :"0",
      "can_withdraw":"true",
      "can_deposit":"true",
      "min_withdraw":"0.01",
      "max_withdraw ":"500", 
      "maker_fee":"0.002",
      "taker_fee":"0.002",
   },
   "ETH":{  
      "name":"ethereum",
      "unified_cryptoasset_id":"2",
      "can_withdraw":"true",
      "can_deposit":"true",
      "min_withdraw":"0.5",
      "max_withdraw ":"50000",
      "maker_fee":"0.002",
      "taker_fee":"0.002",
   }
}
```


###
Assets response descriptions

| Name  | Type  | Status | Description |
| :------------ |:---------------:| -----:|  -----|
| name      | string | Recommended | Name of cryptocurrency|
| unified_cryptoasset_id  | integer | Recommended |Unique ID of cryptocurrency assigned by Unified Cryptoasset ID|
|can_withdraws  | boolean | Recommended | Identifies whether withdraws are enabled or disabled.|
|can_deposit  | boolean | Recommended | Identifies whether deposits are enabled or disabled.|
|min_withdraw  | decimal | Recommended | Identifies the single minimum withdraw amount of a cryptocurrency. |
|max_withdraw  | decimal | Recommended | Identifies the single maximum withdraw amount of a cryptocurrency.|
|maker_fee  | decimal | Recommended | Fees applied when liquidity is added to the order book. |
|can_withdraws  | decimal | Recommended | Fees applied when liquidity is removed from the order book. |


### <a name="api2">ENDPOINT 2</a>
**Get /api/oms/v1/cmc/ticker**

**The ticker endpoint is to provide a 24-hours pricing and volume summary for each market pair available on the exchange.**

Sample Get https://www.hcoin.com/api/oms/v1/cmc/ticker

#### 
```json
{  
   "BTC_USDT":{  
      "base_id":"0",
      "quote_id":"7",
      "last_price":"8500",
      "quote_volume":"17000",
      "base_volume":"2",
      "isFrozen":"1"
   },
   "HCOIN_USDT":{  
      "base_id":"54",
      "quote_id":"7",
      "last_price":"0.005",
      "base_volume":"14300000",
      "quote_volume":"71500",
      "isFrozen":"1"
   }
}

```

###
Ticker  response descriptions

| Name  | Type  | Status | Description |
| :------------ |:---------------:| -----:|  -----|
| base_id      | integer | Recommended | The quote pair Unified Cryptoasset ID.|
| quote_id  | decimal | Recommended |The base pair Unified Cryptoasset ID.|
|last_price  | decimal | Mandatory | The price of the last executed order|
|base_volume  | decimal | Mandatory | 24 hours trading volume in base pair volume|
|quote_volume  | decimal | Mandatory | 24 hours trading volume in quote pair volume |
|isFrozen  | integer | Recommended | Indicates if the market is currently enabled (1) or disabled (0).|

### <a name="api3">ENDPOINT 3</a>

**Get /api/oms/v1/cmc/orderbook/{market_pair}/{depth}/{level}**

**The order book endpoint is to provide a complete level 2 order book (arranged by best asks/bids) with full depth returned for a given market pair.**

Sample Get https://www.hcoin.com/api/oms/v1/cmc/orderbook/btc_usdt/20/1


###
Parameters

| Name  | Type  | Status | Description |
| :------------ |:---------------:| -----:|  -----|
| market_pair      | string | Mandatory |  A pair such as "BTC_USDT".|
| depth  | int | Recommended |Orders depth quantity:[0,5,10,20,50,100,500]Not defined or 0 = full order book|
|level  | int | Recommended | Level 1 – Only the best bid and ask.Level 2 – Arranged by best bids and asks. Level 3 – Complete order book, no aggregation.|

#### 
```json
{  
   "timestamp":"1570785803",
   "bids":[  
      [  
         8348.15,
	 0.0579
      ],
      [  
         8347.28,
	 0.0616
      ]
   ],
   "asks":[  
      [  
         8358.07,
	 0.0981
      ],
      [  
         8356.07,
	 0.0965
      ]
   ]
}
```

###
Order book response descriptions

| Name  | Type  | Status | Description |
| :------------ |:---------------:| -----:|  -----|
| timestamp      | timestamp | Mandatory |Unix timestamp in milliseconds for when the last updated time occurred.|
| bids  | array | Mandatory |An array containing 2 elements. The offer price and quantity for each bid order.|
|asks  | array | Mandatory | An array containing 2 elements. The ask price and quantity for each ask order.|



### <a name="api4">ENDPOINT 4</a>

**Get /api/oms/v1/cmc/trades/{market_pair}/{type}**

**The trades endpoint is to return data on all recently completed trades for a given market pair.**

Sample Get https://www.hcoin.com/api/oms/v1/cmc/trades/btc_usdt/buy

###
Parameters

| Name  | Type  | Status | Description |
| :------------ |:---------------:| -----:|  -----|
| market_pair      | string | Mandatory |  A pair such as "BTC_USDT".|
| type  | string | Recommended |Query buy side or sell side only.|


```json

[   
   {         
      "tradeID":"67098745",
      "price":"8364.3",
      "base_volume":"0.8437",
      "quote_volume":"7056.95991",
      "trade_timestamp":"1570786104",
      "type":"buy"
   }
]


```

###
Trades  book response descriptions

| Name  | Type  | Status | Description |
| :------------ |:---------------:| -----:|  -----|
| trade_id      | integer | Mandatory |A unique ID associated with the trade for the currency pair transaction.Note: Unix timestamp does not qualify as trade_id.  |
| price  | decimal | Mandatory |Transaction price in base pair volume. |
|base_volume  | decimal | Mandatory | Transaction amount in base pair volume. |
|quote_volume | decimal | Mandatory | Transaction amount in quote pair volume.|
|trade_timestamp  | timestamp | Mandatory | Unix timestamp in milliseconds for when the transaction occurred.|
| type  | string | Mandatory | Used to determine whether or not the transaction originated as a buy or sell.  Buy – Identifies an ask was removed from the order book. Sell – Identifies a bid was removed from the order book.|
