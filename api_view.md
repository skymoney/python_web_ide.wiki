##数据API v1.0.1

|ID|说明|作者|时间|
|-------|-----|:-----:|:-----:|
|1|api 1.0 第一版api|钱程|2016-01-14|
|2|api 1.0.1 修复一些bug|钱程|2016-01-22|

####AnyQuant API

AnyQuant API基于AnyQuant数据构建，主要提供了针对A股市场的历史交易数据，包含了从2006年以来的几乎所有A股交易数据，包括每天的开盘收盘价，最高最低价，成交量等。

####说明

1， 对于请求，下面返回是基于正常数据，如果请求错误，统一格式是

    {'status': 'error', 'data': '错误信息', 'error_code': '定义的错误码'}
	
这里要定义好错误码，注意和http的状态码区别

2，开发中注意缓存，一些接口可以使用缓存，一些则不行

3，每个接口需要本地测试，包括基本的单测+压测，压测可以使用ab(apachebenchmark)测试,具体使用可以搜一下教程，很简单的命令。

4，在每个请求中，需要确保请求头包含有验证信息，如下

Authorization: <Auth_Code>

具体Code后面再给出。这个不影响正常开发。

####接口

* **/api/stocks** 返回全部股票列表

	方法：GET
	
	**默认：如果没有参数，默认返回从最新开始算到前一年的股票数据，例如2016-01-22访问，则返回2015-01-22到2016-01-22的数据，交易所包括所有，sz和sh。**
	
	可选参数：
	* year：选中年份中的所有股票列表；
	* exchange：交易所，目前可以为 sz或sh，代表深交所和上交所
	
	示例：
	
		http://<host:port>/api/stocks/?year=2014&exchange=sh
		这个请求获取2014中上交所的股票列表信息
	
	返回: json数据，股票列表和对应的访问url

      {'status': 'ok', 'data': [{'name': '<stock_0>', 'link': '~/api/stock/<stock_0>'}]}
		
* **/api/stock/< stock_code>** 返回指定股票代码的股票交易数据，默认返回过去一个月的全部交易数据

	方法：GET

  **默认：返回过去一个月的全部字段的交易数据**
	
	可选参数：
	* start：起始时间，格式'YYYY-mm-dd'
	* end：结束时间，格式'YYYY-mm-dd'
	* fields：指定数据字段，格式 name1+name2
	
	示例请求：
		
		  http://<host:port>/api/stock/sh600000/?start=2014-10-10&end=2015-10-10&fields=open+high+close
		
	返回: json数据
		
		  {'status': 'ok', 'data': {'name': 'sh600000', trading_info: [{'date': '<date_time>', '<field_name1>': 'value', 'field_name2': 'value'}, ...]}}
	
	
* **/api/benchmark/all** 获取所有可用的benchmark，大盘指数，目前只有沪深300指数
	
	方法：GET
	
	参数：无
	
	示例请求：
		
		http://<host:port>/api/benchmark/all
	
	返回：json数据
	
		{'status': 'ok', 'data': {'name': 'hs300', 'link': 'http://<host:port>/api/benchmark/hs300'}}
		
* **/api/benchmark/< benchmark_name>** 获取指定大盘指数的数据

	方法：GET
	
	**默认：默认返回沪深300从最新到前一年的数据，包含全字段信息。**
	
	可选参数：
	* start: 起始时间，格式 YYYY-mm-dd
	* end: 结束时间，格式 YYYY-mm-dd
	* fields: 可用的交易数据字段，格式 name1+name2+name3
	
	示例请求：
	
		http://<host:port>/api/benchmark/hs300?start=2015-01-01&end=2015-01-30&fields=open+close
	
	返回：json数据
		
		{'status': 'ok', 'data': {'name': 'hs300', 'trdding_info': [{'date': '', '<field_name1>': 'value', '<field_name2>': 'value'}, ...]}}
* **/api/stock/fields** 查看股票的可用交易数据字段，例如开盘价，收盘价等。

	方法： GET
	
	参数： 无
	
	示例请求：
	
		http://<host:port>/api/stock/fields
	返回：json数据，可用的交易数据字段
	
	* open: 开盘价
	* high: 最高价
	* low: 最低价
	* close: 收盘价
	* adj_price: 后复权价
	* volume: 成交量
	* turnover: 换手率
	* pe: 市盈率
	* pb: 市净率

	示例返回
		
    {'status': 'ok', 'data': ['open', 'high', 'low', 'close', 'adj_price', 'volume', 'turnover', 'pe', 'pb']}