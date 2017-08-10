本文档主要说明当前系统支持的数据源类型及其相关协议。

当前支持的数据源类型包括：

* MYSQL
* ORACLE
* MONGODB
* HBASE
* FTP
* POSTGRE

# 1.MYSQL 的数据源结构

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

示例：

    {
      "address": "jdbc:mysql://host:3306",
      "database": "test",
      "user": "root",
      "password": "123456",
      "autoReconnect": true,
      "maxReconnect": 3,
      "useUnicode": true,
      "characterEncoding": "UTF-8"
    }

# 2.ORACLE 的数据源结构

>说明：这里主要描述了关系型数据库的连接参数。

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| host | string | 是 | 数据库所在域名或者ip | 例如192.168.1.1 |
| port | string | 是 | 数据库所在端口号 | 例如：1000 |
| service | string | 是 | oracle数据库的server名称 |  |
| user | string | 是 | 数据库连接用户名 |  |
| password | string | 是 | 数据库连接的用户密码 |  |

示例：

    {
      "host": "localhost",
      "port": "1521",
      "service": "oracl",
      "user": "root",
      "password": "123456",
    }

# 3.MONGODB 的数据源结构

>说明：这里主要描述了 mongodb 的连接参数。

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| address | string | 是 | 数据源的地址 | `mongodb://[username:password@]{ip-address1}:{port},{ip-address2}:{port}/[db]?[authMechanism=MONGODB-CR][&replicaSet=rs0][&maxPoolSize=200]` |
| database | string | 是 | 数据库名 | test |

示例：

    {
      "address": "mongodb://host1:20170,host2:20170,host3:20170/?maxPoolSize=200",
      "database": "test"
    }

    {
      "address": "mongodb://user:password@host1:20170,host2:20170,host3:20170/?authMechanism=MONGODB-CR&maxPoolSize=200",
      "database": "test"
    }

# 4.HBASE 的数据源结构

>说明：这里主要描述了 hbase 的连接参数，为 hbase 的连接参数，当前支持版本是 1.1+。

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| zkQuorum | string | 是 | HBase的zookeeper地址 | `` |
| zkZnodeParent | string | 否 | zk根路径 | /hbase |
| zkPort | string | 否 | zk端口 | 2181 |

示例：

    {
      "zkQuorum": "zk-host1,zk-host2,zk-host3",
      "zkZnodeParent": "/hbase",
      "zkPort":2181
    }

# 5.FTP 的数据源结构

>说明：这里主要描述了 ftp 的连接参数。

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| host | string | 是 | ftp地址 | 127.0.0.1 |
| port | int | 否 | 端口号 | 21 |
| user | string | 否 | 用户名 | ftpuser |
| password | string | 否 | 密码 | ftppassword |

示例：

    {
      "host": "127.0.0.1",
      "port":21,
      "user":"ftpuser",
      "password":"ftppassword"
    }

# 6.POSTGRE 的数据源结构

>说明：这里主要描述了 postgresql 的连接参数。

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| address | string | 是 | 数据源的 jdbc 地址 | jdbc:postgresql://{ip-address}:{port} |
| database | string | 是 | 该数据源对应的数据库名 | test |
| user | string | 是 | 数据库对应的用户名 | root |
| password | string | 是 | 数据库对应的密码 | 123456 |
| other | string | 否 | 扩展字段 | 形如：a=b&c=d 形式，对链接参数进行补充。 |

示例：

    {
      "address": "jdbc:mysql://host:3306",
      "database": "test",
      "user": "root",
      "password": "123456",
    }