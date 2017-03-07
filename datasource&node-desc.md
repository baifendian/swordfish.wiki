
1.枚举状态说明
1. workflow 类型
说明：描述一个workflow的类型，主要用于区分：短任务/长任务/ETL 。
取值
名称
描述
0	SHORT	短任务，指的是 "普通的 ELT 开发"，需要用户编写代码
1	LONG	长任务，指的是 "流式任务的开发"，当前只支持 SparkStreaming
2	ETL	ETL，指的是 "ETL 可视化开发" 的方案
3	ADHOC	即席查询类型


2. workflow 节点类型（已修改为使用名称）

说明：描述一个workflow 节点的类型。
取值
所属 workflow 类型
名称
描述
0	短任务	IMPORT	数据接入，指的是从 关系型数据库等数据源接入数据到 Hdfs/Hive
1	
EXPORT	数据导出，指的是从 Hive/Hdfs 中导出数据到 "关系型数据库/Mongodb" 等
2	
MR	mr 任务
3	
SQL	sql 任务
4	
SPARK_BATCH	spark 短任务（非流任务）
5	
VIRTUAL	虚拟节点
6	
SHELL	shell 任务类型
......	


100	长任务	SPARK_STREAMING	spark 长任务（流）
......	


200	ETL	AGGREGATOR	
分组聚合
201	
DEDUPLICATION	
去重
202	
EXPRESSION	
表达式
203	
FILTER	
过滤
204	
INPUT	
输入
205	
JOINER	
连接
206	
LOOKUP	
查询
207	
OUTPUT	
输出
208	
RANK	
排行
209	
ROUTER	
路由
210	
SORTER	
排序
211	
UNION	
联合
212	
EXIST	
存在
213	
VIRTUAL_INPUT	
虚拟结点
214	
LIMIT	条目限制
215	
ETL_EXPORT	导出
......	


300	即席查询	ADHOC_SQL	即席查询 sql 语句

资源类型
说明：上传资源的时候，会指定具体的资源类型，资源的类型当前支持下面这些类型（前端实际上会做校验）。
取值
名称
描述
0	JAR	jar
1	FILE	file
2	ARCHIVE	archive
参数类型
0	CUSTOM_PARAM	自定义参数
1	SYSTEM_PARAM	系统参数
数据库类型
取值
名称
描述
0	HIVE	hive
1	MYSQL	mysql
2	MONGODB	mongodb
3	HBASE11	hbase11
4	REDIS	redis
5	FTP	ftp
6	HDFS	hdfs

调度周期类型
取值
名称
描述
0	MINUTE	分钟
1	HOUR	小时
2	DAY	
天
3	WEEK	周
4	MONTH	月
workflow 依赖执行的策略
取值
名称
描述
0	NO_DEP_PRE	不依赖上一调度周期
1	DEP_PRE	自动依赖等待上一周期结束才能继续
1.数据源说明
当前支持类型包括：mysql、oracle、sql-server、hbase0.9、hbase1.1、redis、mongodb。
1.1 mysql 的数据源结构
字段名
类型
是否必须
描述
说明
address	STRING	是	数据源的 jdbc 地址	jdbc:mysql://172.18.1.22:3306
database	STRING	是	该数据源对应的数据库名	test
user	STRING	是	数据库对应的用户名	root
password	STRING	是	数据库对应的密码	123456
autoRec	BOOLEAN	否	当数据库连接丢失时是否自动连接，1为true，0为false	
maxRec	INT	否	如果auto_rec为true,此参数为重试次数，缺省为3次 	
initialTimeout	INT	否	如果auto_rec为true,此参数为重新连接前等待的秒数 	
useUnicode	BOOLEAN	否	是否使用unicode输出，1为true，0为false	
characterEncoding	STRING	否	如果useUnicode,该参数指定encoding类型	
1.2 mongodb 的数据源结构
字段名
类型
是否必须
描述
说明
address
STRING
是
数据源的ip地址
mongodb://172.24.2.50:2700,172.24.2.51:2700/
database	STRING	是	数据库名	
1.3 hbase1.1 的数据源结构
字段名
类型
是否必须
描述
说明
address	STRING	是	hbase的主地址，hbase.rootdir	
hdfs://ip:9000/hbase
zkQuorum	String	是	zookeeper的地址，hbase.zookeeper.quorum	
hadoop01:2181,hadoop02:2181,hadoop03:2181
distributed	boolean	是	hbase是否分布式系统，hbase.cluster.distributed	true
1.4 redis 的数据源结构
字段名
类型
是否必须
描述
说明
ip	STRING	是	redis的服务器地址	
172.18.1.22
port	int	否	redis的服务器端口	

password	string	否	redis的密码	password
2.任务类型说明
当前支持类型包括：mr、hql、spark、shell、import、export、upload。
2.1 mr 任务的 param 对象
参数
类型
是否必选
描述
说明
mainJarResInfo	jsonObject	是	主jar包资源信息	类型参考 ResInfo 说明，注意：这里的 ResInfo 没有别名
mainClass	string	是	运行主函数所在的 class	使用 class 的完全限定名
args	jsonArray	否	参数信息	main 函数中的参数，每个元素是一个 string
properties	jsonArray	否	配置信息	每个元素是一个 propertie 对象，这里对应 -D
filesResInfos	jsonArray	否	引用的文件名列表	这里对应 -files
archivesResInfos	jsonArray	否	压缩包资源名列表	这里对应 -archives
jarsResInfos	jsonArray	否	jar 包 资源名列表	每这里对应 -libjars
propertie 对象说明：
参数
类型
是否必选
描述
说明
prop	string	是	配置名	
value	string	否	配置值	
2.2 hql 任务的 param 对象
参数
类型
是否必选
描述
说明
value	string	是	sql 语句原始内容	
2.3 spark 短任务的 param 对象
参数
类型
是否必选
描述
说明
mainJarResInfo	jsonObject	是	主jar包名	主jar包资源名
mainClass
string
是
运行主函数所在的 class
使用 class 的完全限定名
args	jsonArray	否	参数信息	main 函数中的参数，每个元素是一个 string
deployMode
string
是
部署模式，应该提供下拉选项，不过当前只有一个选项: cluster

driverMemory
int
否
单位 M，driver 的内存大小，默认为 512M
--driver-memory 512M
driverCores
int
否
默认为 1
--driver-cores 1
numExecutors
int
否
executor 的个数，默认为 2
--num-executors 2
executorMemory
int
否
单位 M，executor 的内存大小，默认为 1024M
--executor-memory 1024M
executorCores
int
否
executor 的个数，默认为 2
--executor-cores 2
properties	jsonArray	否	配置信息	每个元素是一个 propertie 对象，这里对应 --conf
filesResInfos
jsonArray
否
引用的文件资源名列表
这里对应 --files
archivesResInfos
jsonArray
否
压缩包资源名列表
这里对应 --archives
jarsResInfos
jsonArray
否
jar 包 资源名列表
这里对应 --jars
2.4 Shell 任务的 param 对象
参数
类型
是否必选
描述
说明
value	string	是	shell 脚本，支持资源加载	 包括换行信息

为方便hive自定义函数的管理，避免开发人员在各自的作业中都需写加载jar和创建临时函数的sql，同时也方便了即席查询的使用。这里提供统一管理hive自定义函数的功能。目前只支持在项目级别定义hive自定义函数
# 1. 新建自定义函数
>说明：增加项目的自定义函数，需对项目有修改权限或项目所有者才能调用。 
 
    POST    /projects/:projectname/functions
    Parameters: name={name}&className={className}&resourceName={resourceName}&desc={desc}&command={command}&feature={feature}
  
    Response:
    Status: 201 Created
    {
      "name": "bdiUrlHash",
      "className": "com.bfd.bdi.udf.UrlHash",
      "command": "bdiUrlHash(X)",
      "resourceName":"bdiUdf.jar",
      "feature":"url的hash处理",
      "desc":"",
      "createTime": 1468391778,
      "modifyTime": 1468391778,
      "projectName": "the name of project",
      "owner": "bdi_user"
    }
 
请求参数：
 
|参数|类型|是否必选|描述|说明|
|:-----------:|:-----------:|:-----------:|:-----------:|:-----------|
|projectId|int|是|项目id||
|name|string|是|函数名称|项目下全局唯一|
|className|string|否|类名|包含主函数的类|
|resourceName|string|是|资源名| |
|command |string|是|函数命令| |
|desc|string|否|参数说明| |
|feature|string|是|函数用途| |


#2. 修改自定义函数
>说明：修改项目的自定义函数，需对项目有修改权限或项目所有者才能调用。 函数名不能修改

    PUT /projects/:projectname/functions/:functionname
      
    Response:
    Status: 200 OK

请求和返回同上。

#3. 删除自定义函数
>说明：删除项目的自定义函数，需对项目有修改权限或项目所有者才能调用。

    DELETE   /projects/:projectname/functions/:functionname
      
    Response:
    Status: 204 No Content
 
#4. 查看自定义函数
>说明：查看项目的自定义函数列表，需对项目有查看权限或项目所有者才能调用。 

    GET /projects/:projectname/functions
  
    Response:
    Status: 200 OK
    [
    {
      "name": "bdiUrlHash",
      "className": "com.bfd.bdi.udf.UrlHash",
      "command": "bdiUrlHash(X)",
      "resourceName":"bdiUdf.jar",
      "feature":"url的hash处理",
      "desc":"",
      "createTime": 1468391778,
      "modifyTime": 1468391778,
      "projectName": "the name of project",
      "owner": "bdi_user"
    }]