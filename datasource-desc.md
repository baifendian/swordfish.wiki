本文档主要说明当前系统支持的数据源类型及其相关协议。

当前支持的数据源类型包括：

* mysql
* oracle
* sql-server
* mongodb
* hbase0.9
* hbase1.1
* redis
* ftp

# 1.mysql/oracle/sql-server 的数据源结构

>说明：这里主要描述了关系型数据库的连接参数。

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| address | string | 是 | 数据源的 jdbc 地址 | jdbc:mysql://{ip-address}:{port} |
| database | string | 是 | 该数据源对应的数据库名 | test |
| user | string | 是 | 数据库对应的用户名 | root |
| password | string | 是 | 数据库对应的密码 | 123456 |
| autoReconnect | bool | 否 | 当数据库连接丢失时是否自动连接 | 默认为 false |
| maxReconnect | int | 否 | 如果 autoReconnect 为 true, 此参数为重试次数 | 默认为 3 |
| initialTimeout | int | 否 | 如果 autoReconnect 为 true, 此参数为重新连接前等待的秒数 | 默认为 3 |
| useUnicode | bool | 否 | 是否使用 unicode 输出 | 默认为 false |
| characterEncoding | string | 否 | 如果 useUnicode 为 true, 该参数指定 encoding 类型 | 默认为 UTF-8 |

# 2.mongodb 的数据源结构

>说明：这里主要描述了 mongodb 的连接参数。

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| address | string | 是 | 数据源的地址 | `mongodb://[username:password@]{ip-address1}:{port},{ip-address2}:{port}/[db]?[authMechanism=MONGODB-CR][&replicaSet=rs0][&maxPoolSize=200]` |
| database | string | 是 | 数据库名 | |

# 3.hbase0.9 的数据源结构

>说明：这里主要描述了 hbase 的连接参数，为 hbase 0.9 版本的连接参数。

# 4.hbase1.1 的数据源结构

>说明：这里主要描述了 hbase 的连接参数，为 hbase 1.1 版本的连接参数。

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| address | string | 是 | hbase 的主地址，hbase.rootdir | hdfs://{ip-address1}:{port}/hbase |
| zkQuorum | string | 是 | zookeeper 的地址，hbase.zookeeper.quorum | {zk-address1}:{port},{zk-address2}:{port},{zk-address3}:{port} |
| distributed | boolean | 是 | hbase 是否分布式系统，hbase.cluster.distributed | |

# 5.redis 的数据源结构

>说明：这里主要描述了 redis 的连接参数。

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| ip | string | 是 | redis 的服务器地址 | |
| port | int | 否 | redis 的服务器端口 | |
| password | string | 否 | redis 的密码 | |

# 6.ftp 的数据源结构

>说明：这里主要描述了 ftp 的连接参数。

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| | | | | |