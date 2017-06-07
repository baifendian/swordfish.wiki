本文档主要说明当前系统支持的任务类型及其相关协议。

当前支持的任务类型包括：

* MR: map-reduce
* HQL: hive-sql
* PRESTO
* SPARK: spark 批任务
* SPARK_STREAMING: spark 流任务
* SHELL
* IMPORT: 指的是将 关系型/Nosql 数据库导入到 Hive/HDFS 的过程
* EXPORT: 与 `import` 相反
* UPLOAD: 本地文件上传到 Hive/HDFS 中
* VIRTUAL: 无实际意义，用于做节点间的依赖同步

# 1.MR 任务的参数信息

>说明：这里描述了 map-reduce 对应的配置参数信息。

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| mainClass | string | 是 | 主函数的 class | 使用 class 的完全限定名 |
| mainJar | jsonObject | 是 | 主 jar 包 | jar 包文件名称 |
| args | string | 否 | 命令行参数信息 | **这里支持变量替换** |
| properties | jsonArray | 否 | 配置参数信息 | 这里对应 -D |
| files | jsonArray | 否 | 引用的文件名列表 | 这里对应 -files |
| archives | jsonArray | 否 | 引用的压缩包资源名列表 | 这里对应 -archives |
| libJars | jsonArray | 否 | 引用的 jar 包列表 | 这里对应 -libjars |

mainJar 及 libJars 数组中每个元素说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| scope | enum | 否 | 资源域 | 可取值有 `PROJECT`-表示项目级别的资源，`WORKFLOW`-表示工作流级别的资源，默认为 `PROJECT` |
| res | string | 是 | 资源名称 | 如果 `scope` 是 `PROJECT`, 会根据 `res` 取项目级别的资源，如果是 `WORKFLOW`，直接引用的是本地的文件 |

properties 说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| prop | string | 是 | 参数 key | |
| value | string | 是 | 参数 value | |

files/archives 说明：

>由于其为 jsonArray 格式，我们这里描述的是其每个元素的定义。

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| scope | enum | 否 | 资源域 | 参考 `mainJar` 中说明 |
| res | string | 是 | 资源名称 | 参考 `mainJar` 中说明 |
| alias | string | 否 | 资源别名 | |

为了说明系统功能，有两个假设：

1. 假设我们上传了项目级资源 `wordcount-examples.jar`, `ABC.conf`, `JOB.zip` （注意项目级资源是没有路径信息的）
2. 假设在该节点所在的工作流中，有工作流级资源 `lib/tokenizer-0.1.jar`, `conf/HEL.conf` （注意工作流级资源是通过路径进行引用的）

配置示例：

    {
      "mainClass": "com.baifendian.mr.WordCount",
      "mainJar": {
          "scope": "PROJECT", // project level
          "res": "wordcount-examples.jar"
      },
      "args": "/user/joe/wordcount/input /user/joe/wordcount/output",
      "properties": [{
          "prop": "wordcount.case.sensitive",
          "value": "true"
        }, {
          "prop": "stopwords", 
          "value": "the,who,a,then"
        }
      ],
      "files": [{
          "res": "ABC.conf",
          "alias": "aa"
        }, {
          "scope": "WORKFLOW", // workflow level
          "res": "conf/HEL.conf",
          "alias": "hh"
        }
      ],
      "archives": [{
          "res": "JOB.zip",
          "alias": "jj"
        }
      ],
      "libJars": [{
          "scope": "WORKFLOW", 
          "res": "lib/tokenizer-0.1.jar"
        }
      ]
    }

对上面的配置，系统会下载项目的文件以及工作流的文件到本地（如果有冲突，**优先取工作流级的资源**），这里会下载：

    ABC.conf
    conf/HEL.conf
    lib/tokenizer-0.1.jar
    JOB.zip

上面的配置生成的语句为：

    hadoop jar wordcount-examples.jar com.baifendian.mr.WordCount -Dwordcount.case.sensitive=true -Dstopwords=the,who,a,then -files ABC.conf#aa,conf/HEL.conf#hh -libjars lib/tokenizer-0.1.jar -archives JOB.zip#jj /user/joe/wordcount/input /user/joe/wordcount/output

# 2.HQL 任务的参数信息

>说明：描述一个 hive-sql 的参数信息。

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| sql | string | 是 | sql 语句原始内容 | **这里支持变量替换** |
| udfs | jsonArray | 否 | 自定义函数描述 | 可能用到自定义函数，这里描述了用到的自定义函数 |

udfs 描述：

>由于其为 jsonArray 格式，我们这里描述的是其每个元素的定义。

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| func | string | 是 | 函数名称 | |
| className | string | 是 | 类名称 | |
| libJars | jsonArray | 是 | 依赖的 jar 包 | 结构和上面的 `mainJar` 一致 |

示例如下：

    {
      "sql": "xxx", 
      "udfs": [{
          "func": "upper",
          "className": "com.baifendian.example.UpperUtils",
          "libJars": [{
            "scope": "PROJECT",
            "res": "upper-0.1.jar"
          }]
        }]
    }

# 3.PRESTO 任务的参数信息

**待定**

# 4.SPARK/SPARK_STREAMING 任务的参数信息

>说明：spark 是完成批处理任务的，spark-streaming 是完成流式任务的，它们的参数配置信息是一样的。

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| mainClass | string | 是 | 同 `MR` | |
| mainJar | jsonObject | 是 | 同 `MR` |
| args | string | 否 | 同 `MR` | **这里支持变量替换** |
| properties | jsonObject | 否 | 同 `MR` | 这里对应 --conf |
| files | jsonArray | 否 | 同 `MR` | 这里对应 --files |
| archives | jsonArray | 否 | 同 `MR` | 这里对应 --archives |
| libJars | jsonArray | 否 | 同 `MR` | 这里对应 --jars |
| deployMode | enum | 否 | 部署模式 | 可选值只有 `CLUSTER`，默认也是 `CLUSTER` |
| driverMemory | string | 否 | driver 的内存大小，如 512M | 对应 --driver-memory |
| driverCores | int | 否 | driver 的 cores 数目 | 默认为：1，对应 --driver-cores |
| numExecutors | int | 否 | executor 的个数 | 默认为：2，对应 --num-executors |
| executorMemory | string | 否 | executor 的内存大小, 如 1024M | 对应 --num-executors |
| executorCores | int | 否 | executor 的 core 数 |默认：2，对应 --executor-cores |

配置示例：

    {
      "mainClass": "com.baifendian.spark.WordCount",
      "mainJar": {
          "scope": "PROJECT", // project level
          "res": "spark-wc-examples.jar"
      },
      "args": "/user/joe/wordcount/input /user/joe/wordcount/output",
      "properties": [{
          "prop": "wordcount.case.sensitive",
          "value": "true"
        }, {
          "prop": "stopwords", 
          "value": "the,who,a,then"
        }
      ],
      "files": [{
          "res": "ABC.conf",
          "alias": "aa"
        }, {
          "scope": "WORKFLOW", // workflow level
          "res": "conf/HEL.conf",
          "alias": "hh"
        }
      ],
      "archives": [{
          "res": "JOB.zip",
          "alias": "jj"
        }
      ],
      "libJars": [{
          "scope": "WORKFLOW", 
          "res": "lib/tokenizer-0.1.jar"
        }
      ],
      "driverCores": 2,
      "driverMemory": "2048M",
      "numExecutors": 2,
      "executorMemory": "4096M",
      "executorCores": 2
    }

上面的配置生成的语句为：

    spark-submit --class com.baifendian.spark.WordCount \
                 --master yarn \
                 --deploy-mode CLUSTER \
                 --driver-cores 2 \
                 --driver-memory 2048M \
                 --num-executors 2 \
                 --executor-cores 2 \
                 --executor-memory 4096M \
                 --jars lib/tokenizer-0.1.jar \
                 --files ABC.conf#aa,conf/HEL.conf#hh \
                 --archives JOB.zip#jj \
                 --conf "wordcount.case.sensitive=true" \
                 --conf "stopwords=the,who,a,then" \
                 spark-wc-examples.jar /user/joe/wordcount/input /user/joe/wordcount/output

# 5.SHELL 任务的参数信息

>说明：shell 任务是一种非常灵活的任务类型，用户可以在 shell 中完成完成很多原生没有提供的工作，比如运行一个 java/python 查询，甚至是完成一个 mr 或者 spark 任务的提交。

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| script | string | 是 | shell 脚本信息 | **这里支持变量替换** |
| resources | jsonArray\<string\> | 否 | 该脚本依赖的资源，注意，这里仅仅需要注明项目基本的资源 | 列表中的每个元素表明依赖的项目级资源名称 |

配置示例：

    {
      "script": "#!/bin/bash\npwd\njava -classpath examples.jar com.baifendian.example.HelloWorld",
      "resources": [{
          "scope": "PROJECT", // project level
          "res": "examples.jar"
        }
      ]
    }

# 6.IMPORT 任务的参数信息

## 6.1.MYSQL 导入到 HIVE
>说明：从 mysql 导入到 hive 表中。

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| type | string | 是 | 导入导出的类型 | 必须是 "MysqlToHive" |
| reader| jsonObject | 是 | 读规则参数 |  |
| writer | jsonObject| 是 | 写规则参数 |  |
| setting | jsonObject| 是 | 其他导入规则 |  |

reader 中每个元素说明如下：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| datasource | string | 是 | 数据源名称 |  |
| table | array | 是 | 需要导入的表列表，可以是多张表，但是必须相同的schema结构,支持动态规则 test_$[yyyyMMdd]，关于自定义参数相关内容，详见：[[参数说明|parameter desc]] |
| splitPk | boolean | 否 | 是否尝试根据主键分片 | 目前只支持整形的主键分片，使用主键是为了保证数据分布均匀，避免出现偏移 |
| where | string | 否 | 筛选条件 | 不需要要写where，不支持limit等，只支持合法的where语句 |
| querySql | string | 否 | 查询语句 | 如果需要做复杂查询，这里可以指定查询语句 |
| column | array | 是 | 需要读取的字段 | 用户需要按照Mysql SQL语法格式: ["id", "`table`", "1", "'bazhen.csy'", "null", "to_char(a + 1)", "2.3" , "true"] id为普通列名，`table`为包含保留在的列名，1为整形数字常量，'bazhen.csy'为字符串常量，null为空指针，to_char(a + 1)为表达式，2.3为浮点数，true为布尔值。 |

writer 中每个元素说明如下：
注意：当前导入不支持hive中的高级类型。

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| database | string | 是 | 需要导入的数据库名 | |
| table | string | 是 | 需要导入的表名,支持动态规则 test_$[yyyyMMdd]，关于自定义参数相关内容，详见：[[参数说明|parameter desc]] | |
| writeMode | enum | 否 | 写入模式 | 支持 append 追加，和overwrite 覆盖 |
| column | jsonArray | 是 | 需要写入的字段 | 与reader的中的字段按照数组顺序一一对应 |

writer.column 中每个字段说明如下：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| name | string | 是 | 字段名称 | |
| type | enum | 是 | 字段类型 | 目前仅支持与以下Hive数据类型： 数值型：TINYINT,SMALLINT,INT,BIGINT,FLOAT,DOUBLE 字符串类型：STRING,VARCHAR,CHAR 布尔类型：BOOLEAN 时间类型：DATE,TIMESTAMP，目前不支持：decimal、binary、arrays、maps、structs、union类型 |

mysql类型到hive类型的转换支持列表

| mysql类型 | 支持的hive类型 | 说明 |
| ------------ | :-------------: | ------------- |
| int, tinyint, smallint, mediumint, int, bigint | TINYINT,SMALLINT,INT,BIGINT | |
| float, double, decimal | FLOAT,DOUBLE | |
| varchar, char, tinytext, text, mediumtext, longtext, year | STRING,VARCHAR,CHAR | |
| date, datetime, timestamp, time | DATE,TIMESTAMP | |
| bit, bool | BOOLEAN | |
| tinyblob, mediumblob, blob, longblob, varbinary | 不支持 | |

setting 字段配置说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| speed | jsonObject | 否 | 流量控制 | |
| errorLimit | jsonObject | 否 | 脏数据控制|  |

setting.speed 字段配置说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| channel | int | 否 | 控制并发数 | |
| byte | int | 否 | 同步时的速度 |  |

setting.errorLimit 字段配置说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| record | int | 否 | 脏数据阈值 | |
| percentage | int | 否 | 脏数据占百分比阈值 |  |


配置示例：

```
{
  "reader": {
    "column": [
      "`id`",
      "`name`",
      "`email`",
      "`desc`",
      "`phone`",
      "`password`",
      "`role`",
      "`proxy_users`",
      "`create_time`",
      "`modify_time`"
    ],
    "datasource": "test11",
    "table": [
      "table1",
      "table2"
    ],
    "splitPk": false,
    "where": "id > 0"
  },
  "writer": {
    "database": "test",
    "table": "table",
    "writeMode": "append",
    "column": [
      {
        "name": "id",
        "type": "VARCHAR"
      },
      {
        "name": "name",
        "type": "VARCHAR"
      },
      {
        "name": "email",
        "type": "VARCHAR"
      },
      {
        "name": "desc",
        "type": "VARCHAR"
      },
      {
        "name": "phone",
        "type": "VARCHAR"
      },
      {
        "name": "password",
        "type": "VARCHAR"
      },
      {
        "name": "role",
        "type": "VARCHAR"
      },
      {
        "name": "proxy_users",
        "type": "VARCHAR"
      },
      {
        "name": "create_time",
        "type": "VARCHAR"
      },
      {
        "name": "modify_time",
        "type": "VARCHAR"
      }
    ]
  },
  "setting": {
    "speed": {
      "channel": 1,
      "byte": 104857600
    },
    "errorLimit": {
      "record": 3,
      "percentage": 0.05
    }
  }
}
```

## 6.2.MYSQL 导入到 HDFS

>说明：从 mysql导出到HDFS。

除writer配置外，参考mysql 导入 hive协议。

writer 中每个元素说明如下：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| path | string | 是 | HDFS路径名 | |
| fileName | string | 是 | 需要导入的文件名,支持动态规则 test_$[yyyyMMdd]，关于自定义参数相关内容，详见：[[参数说明|parameter desc]] | |
| writeMode | enum | 否 | 写入模式 | 支持 APPEND 追加，和OVERWRITE 覆盖，如果选择OVERWRITE 如果目录下有fileName前缀的文件，直接报错 |
| fileType | enum | 是 | 文件格式 | 目前只支持用户配置为"TEXT"或"ORC"，TEXT表示textfile文件格式，ORC表示orcfile文件格式 |
| column | jsonArray | 是 | 需要写入的字段 | 与reader的中的字段按照数组顺序一一对应 |

writer.column 中每个字段说明如下：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| name | string | 是 | 字段名称 | |
| type | enum | 是 | 字段类型 | HDFS字段类型与hive对应，目前仅支持与以下Hive数据类型： 数值型：TINYINT,SMALLINT,INT,BIGINT,FLOAT,DOUBLE 字符串类型：STRING,VARCHAR,CHAR 布尔类型：BOOLEAN 时间类型：DATE,TIMESTAMP，目前不支持：decimal、binary、arrays、maps、structs、union类型 |

支持的字段映射关系参考mysql 导入 hive。

配置示例：

 ```
{
  "reader": {
    "column": [
      "`id`",
      "`name`",
      "`email`",
      "`desc`",
      "`phone`",
      "`password`",
      "`role`",
      "`proxy_users`",
      "`create_time`",
      "`modify_time`"
    ],
    "datasource": "test11",
    "table": [
      "table1",
      "table2"
    ],
    "splitPk": false,
    "where": "id > 0"
  },
  "writer": {
    "path": "/test/temp/here",
    "fileName": "filetest",
    "writeMode": "append",
    "fileType": "ORC",
    "column": [
      {
        "name": "id",
        "type": "VARCHAR"
      },
      {
        "name": "name",
        "type": "VARCHAR"
      },
      {
        "name": "email",
        "type": "VARCHAR"
      },
      {
        "name": "desc",
        "type": "VARCHAR"
      },
      {
        "name": "phone",
        "type": "VARCHAR"
      },
      {
        "name": "password",
        "type": "VARCHAR"
      },
      {
        "name": "role",
        "type": "VARCHAR"
      },
      {
        "name": "proxy_users",
        "type": "VARCHAR"
      },
      {
        "name": "create_time",
        "type": "VARCHAR"
      },
      {
        "name": "modify_time",
        "type": "VARCHAR"
      }
    ]
  },
  "setting": {
    "speed": {
      "channel": 1,
      "byte": 104857600
    },
    "errorLimit": {
      "record": 3,
      "percentage": 0.05
    }
  }
}
```

## 6.3.本地文件到 HIVE

## 6.3.本地文件到 HDFS

# 7.EXPORT 任务的参数信息

## 7.1 HIVE导出到 MYSQL 或 MONGODB

>说明：从 HIVE导出到mysql或MONGODB 表中。

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| originDbName | string| 是 |源Hive数据库名称|  |
| originTablename| string| 是 | 源Hive表名称| |
| mappingRelation| jsonArray| 是 | 字段映射关系，同导入 |  |
| filter | string| 否 | 过滤条件,不传，则表示不过滤 |添加where语句来过滤你想要的信息，不包含where单词，例如id > 10 and name = 'bfs' |
| targetDatasource| string |是| 目标数据源名称| 数据源名称，可以确定目标是mysql还是mongoDB|
| targetTable | string | 是 | 目标表名 | |
| preStmt| String| 否 | 目标表前置处理 | 写入数据到目的表前，会先执行这里的指定语句。该语句表明会清理符合条件的记录。如果为空字符串或者是没传，表示是不做前置处理。 |
| postStmt|string | 否 |目标表后置处理 |写入数据到目的表后，会执行这里的指定语句。字符串或者是没传，表示是不做后置处理。 |
| writerMode |ENUM| 是 |插入方式|mysql和mongo需要配置， INSERT表示只插入，冲突时不写入， UPDATE 表示只更新 UPDATE_INSERT 表示在冲突时会更新，不冲突时插入 |
|updateKeys |jsonArray| 否|在更新情况下，需要指定更新列||

配置示例：

    {
    "originDbName": "bdi",
    "originTablename": "bdi",
    "mappingRelation": [
        {
         "originField": "name",
         "originType": "VARCHAR",
         "targetField": "name1",
         "targetType": "STRING"
        },
        {
         "originField": "'12'",
         "originType": "CONST",
         "targetField": "hr",
         "targetType": "INT"},
        {
         "originField": "${DATE}",
         "originType": "VARIANT",
         "targetField": "dt",
         "targetType": "STRING",
        },
        {
         "originField": "count()",
         "originType": "EXPRESSION",
         "targetField": "count",
         "targetType": "STRING",
        }
    ],
    "targetDatasource":"bdi_out",
    "targetTable":"user_new",    
    "filter": "dt = '2016-08-27'",
    "writerMode": "INSERT",
    "preStmt": "user_date='2017-05-26'",
    "postStmt": "appkey is null"
    }

## 7.2 HDFS导出到 MYSQL或MONGODB

>说明：从 HDFS导出到mysql或MONGODB 表中。

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| originPath | string| 是 |源HDFS文件地址|  |
|originFileType | string | 是| HDFS文件存储格式| 目前支持格式，text表示textfile文件格式，orc表示orcfile文件格式，rc表示rcfile文件格式，seq表示sequencefile文件格式，csv表示普通hdfs文件格式|
|separator| string| 否|文件分割符| textfile格式文件，需要制定分割符|
|encoding|string| 否| 文件编码|
| mappingRelation| jsonArray| 是 | 字段映射关系，同导入 |  |
| targetDatasource| string |是| 目标数据源名称| 数据源名称，可以确定目标是mysql还是mongoDB|
| targetTable | string | 是 | 目标表名 | |
| preStmt| String| 否 | 目标表前置处理 | 写入数据到目的表前，会先执行这里的指定语句。该语句表明会清理符合条件的记录。如果为空字符串或者是没传，表示是不做前置处理。 |
| postStmt|string | 否 |目标表后置处理 |写入数据到目的表后，会执行这里的指定语句。字符串或者是没传，表示是不做后置处理。 |
| writerMode |ENUM| 是 |插入方式|mysql和mongo需要配置， INSERT表示只插入，冲突时不写入， UPDATE 表示只更新 UPDATE_INSERT 表示在冲突时会更新，不冲突时插入 | 
|updateKeys |jsonArray| 否|在更新情况下，需要指定更新列||

配置示例：

    {
    "originPath ": "/user/bdi/app/user_new",
    "originFileType": "textfile",
    "separator":"\t"
    "mappingRelation": [
        {
         "originField": "name",
         "originType": "VARCHAR",
         "targetField": "name1",
         "targetType": "STRING"
        },
        {
         "originField": "'12'",
         "originType": "CONST",
         "targetField": "hr",
         "targetType": "INT"},
        {
         "originField": "${DATE}",
         "originType": "VARIANT",
         "targetField": "dt",
         "targetType": "STRING",
        },
        {
         "originField": "count()",
         "originType": "EXPRESSION",
         "targetField": "count",
         "targetType": "STRING",
        }
    ],
    "targetDatasource":"bdi_out",
    "targetTable":"user_new",    
    "writerMode": "INSERT",
    "preStmt": "user_date='2017-05-26'",
    "postStmt": "appkey is null"
    }

# 8.UPLOAD 任务的参数信息

>说明：指的是将文件上传到 HIVE 表中。

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| file | string | 是 | 要上传的文件 | 这里是工作流一起上传的一个文件 |
| separator | string | 是 | 文件中字段的分隔符号 | 比如 "," |
| coding | string | 否 | 文件的字符编码 | 默认为 UTF-8 |
| hasTitle | bool | 是 | 文件的行首是否为标题 | |
| targetDB | string | 是 | 目标数据库 | |
| targetTable | string | 是 | 目标表名 | |
| mappingRelation | jsonArray | 是 | 字段匹配关系，如果是文件里的列，传入的值是列数组的下标 | |
| writerMode | enum | 是 | 写入模式 | `INSERT`-表示插入，`OVERWRITE`-表示覆盖 |

mappingRelation 中每个元素说明如下：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| originField | string | 是 | 源字段名称 | 例如为 `col_0` |
| originFieldType | string | 否 | 源字段类型，如 "VARIANT", "CONST", "NULL", "OTHERS" | 默认为 "OTHERS" |
| targetField | string | 是 | 目标字段名称 | 例如为 `f1` |

配置示例：

    {
      "file": "country.txt",
      "separator": ";",
      "coding": "UTF-8",
      "hasTitle": true, // 表示第一行是标题信息
      "targetDB": "test",
      "targetTable": "country",
      "mappingRelation": [ {
          "originField": "${DATE}",
          "originFieldType": "VARIANT",
          "targetField": "name"
        }, {
          "originField": "col_2",
          "targetField": "province"
        }
      ],
      "writerMode": "insert" 
      }

# 9.VIRTUAL 任务的参数信息

>说明：该任务类型实际上是作为依赖使用，比如在一个 DAG 中，任务 `D、E` 需要依赖 `A、B、C` 完成，这个时候可以配置一个虚拟结点 `V` 依赖 `A、B、C`，而 `D、E` 只需要依赖 `V` 即可。

该任务类型没有参数信息。