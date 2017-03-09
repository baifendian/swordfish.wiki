本文档主要说明支持的数据源以及任务类型，并定义了相关的协议。

# 1.数据源说明

当前支持的数据源类型包括：

* mysql
* oracle
* sql-server
* mongodb
* hbase0.9
* hbase1.1
* redis
* ftp

## 1.1.mysql/oracle/sql-server 的数据源结构

>说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| address | string | 是 | 数据源的 jdbc 地址 | jdbc:mysql://{ip-address}:{port} |
| database | string | 是 | 该数据源对应的数据库名 | test |
| user | string | 是 | 数据库对应的用户名 | root |
| password | string | 是 | 数据库对应的密码 | 123456 |
| autoRecon | bool | 否 | 当数据库连接丢失时是否自动连接 | 默认为 false |
| maxRecon | int | 否 | 如果 autoRecon 为 true, 此参数为重试次数 | 默认为 3 |
| initialTimeout | int | 否 | 如果 autoRecon 为 true, 此参数为重新连接前等待的秒数 | 默认为 3 |
| useUnicode | bool | 否 | 是否使用 unicode 输出 | 默认为 false |
| characterEncoding | string | 否 | 如果 useUnicode 为 true, 该参数指定 encoding 类型 | 默认为 UTF-8 |

## 1.2.mongodb 的数据源结构

>说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| address | string | 是 | 数据源的地址 | mongodb://{ip-address1}:{port},{ip-address2}:{port}/ |
| database | string | 是 | 数据库名 | |

## 1.3.hbase0.9 的数据源结构

>说明：

## 1.4.hbase1.1 的数据源结构

>说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| address | string | 是 | hbase 的主地址，hbase.rootdir | hdfs://{ip-address1}:{port}/hbase |
| zkQuorum | string | 是 | zookeeper 的地址，hbase.zookeeper.quorum | {zk-address1}:{port},{zk-address2}:{port},{zk-address3}:{port} |
| distributed | boolean | 是 | hbase 是否分布式系统，hbase.cluster.distributed | |

## 1.5.redis 的数据源结构

>说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| ip | string | 是 | redis 的服务器地址 | |
| port | int | 否 | redis 的服务器端口 | |
| password | string | 否 | redis 的密码 | |

## 1.6.ftp 的数据源结构

>说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| | | | | |

# 2.任务类型说明

当前支持的任务类型包括：

* mr
* hql
* presto
* spark
* spark-streaming
* shell
* import
* export
* upload

## 2.1.mr 任务的参数信息

>说明：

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

## 2.2.hql 任务的参数信息

>说明：

参数
类型
是否必选
描述
说明
value	string	是	sql 语句原始内容	

## 2.3.presto 任务的参数信息

## 2.4.spark 任务的参数信息

## 2.5.spark-streaming 任务的参数信息

## 2.6.shell 任务的参数信息

## 2.7.import 任务的参数信息

## 2.8.export 任务的参数信息

## 2.9.upload 任务的参数信息

2.3 spark 短任务的 param 对象

>说明：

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