Get hcoin currency quotes

1.	Get /api/oms/v1/common/tickers   Get hcoin currency quotes
URL https://www.hcoin.com/api/oms/v1/common/tickers
Example
 ![](https://github.com/hcoinex/api_en/blob/master/1.png)




Return value description 
![](https://github.com/hcoinex/api_en/blob/master/2.png)
 
2.	Get /api/oms/v1/common/depth Get the depth of the hcoin currency market
URL https://www.hcoin.com/api/oms/v1/common/depth
Example
![](https://github.com/hcoinex/api_en/blob/master/3.png)

 
Return value description 
![](https://github.com/hcoinex/api_en/blob/master/4.png)
 
Request parameter
Name	Type	Required	Description
symbol	String	Yes	eth_btc
size	Integer	No	value: 1-200
3.	Get /api/oms/v1/ac/trades  Get hcoin currency transaction information
URL https://www.hcoin.com/api/oms/v1/ac/trades
Example 
![](https://github.com/hcoinex/api_en/blob/master/5.png)
 
Return value description 
![](https://github.com/hcoinex/api_en/blob/master/6.png)
 
Request parameter
Name	Type	Required	Description
symbol	String	Yes	ltc_btc
since	Long	No	the returned data does not include the current tid value, and returns up to 60 data
4.	Get /api/oms/v1/ac/kline Get the coin-to-k line data of hcoin
URL https://www.hcoin.com/api/oms/v1/ac/kline
Example
![](https://github.com/hcoinex/api_en/blob/master/7.png)
 


Return value description 
![](https://github.com/hcoinex/api_en/blob/master/8.png)
 
Request parameter
Name	Type	Required	Description
type	String	Yes	K line time type（1min,3min,5min,15min,30min,1hour,2hour,4hour,6hour,12hour,day,3day,week）
symbol	String	Yes	btc_usdt
size	int	No	Number of returned
5.	Get /api/oms/v1/ac/exchangeInfo Get transaction currency pair information
URL https://www.hcoin.com/api/oms/v1/ac/exchangeInfo
Example
![](https://github.com/hcoinex/api_en/blob/master/9.png)
 
Return value description  
![](https://github.com/hcoinex/api_en/blob/master/10.png)
 
6.	Get /api/oms/v1/common/count Get hcoinToken circulation and destruction
URL https://www.hcoin.com/api/oms/v1/common/count
Example
![](https://github.com/hcoinex/api_en/blob/master/12.png)
 

