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
| deployMode | enum | 否 | 部署模式 | 可选值只有 `cluster`，默认也是 `cluster` |
| driverMemory | int | 否 | 单位 M, driver 的内存大小 | 默认为：512，对应 --driver-memory |
| driverCores | int | 否 | driver 的 cores 数目 | 默认为：1，对应 --driver-cores |
| numExecutors | int | 否 | executor 的个数 | 默认为：2，对应 --num-executors |
| executorMemory | int | 否 | 单位 M, executor 的内存大小 | 默认为：1024M，对应 --num-executors |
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
      "driverMemory": "2048",
      "numExecutors": 2,
      "executorMemory": 4096,
      "executorCores": 2
    }

上面的配置生成的语句为：

    spark-submit --class com.baifendian.spark.WordCount \
                 --master yarn \
                 --deploy-mode cluster \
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

## 6.1.导入到 HIVE
>说明：从mysql导入到 HIVE 表中。

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| originName | string| 是 |源数据源名称|  |
| originTablename| string| 是 | 源表名称|支持动态规则 test_$[yyyyMMdd]，关于自定义参数相关内容，详见：[[参数说明|parameter desc]] |
| originColumns| jsonArray| 是 | 源字段列表|  |
| mappingRelation| jsonArray| 是 | 字段映射关系 |  |
| filter | string| 否 | 过滤条件,不传，则表示不过滤 |添加where语句来过滤你想要的信息，不包含where单词，例如id > 10 and name = 'bfs' |
| targetType | ENUM |是| 目标类型，HDFS / HIVE|此处固定为HIVE|
| targetDB | string | 是 | 目标数据库 | |
| targetTable | string | 是 | 目标表名 | |
| targetColumns| jsonArray| 是 | 目标字段列表|  |
| writerMode | enum | 是 | 写入模式 | `INSERT`-表示插入，`OVERWRITE`-表示覆盖 |
| splitBy |string | 根据指定列在map过程中对任务进行切分 | |
| mapNum |string | 实现并发数控制，默认是4，不要大于系统分布数 | |


originColumnData结构说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| name| string| 是 | 字段名称|  |
| type| string| 是 | 字段类型 | |
| partition| boolean | 是 | 是否分区| 默认 false |
| pk |	boolean	| 否| pk |默认 false|


mappingRelation 中每个元素说明如下：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| originField | string | 是 | 源字段名称 | 例如为 `col_0` |
| originFieldType | string | 否 | 源字段类型，如 "VARIANT", "CONST", "NULL", "OTHERS" | 默认为 "OTHERS" |
| targetField | string | 是 | 目标字段名称 | 例如为 `f1` |


配置示例：

    {
    "originName": "MYSQL",
    "originTablename": "test_$[yyyyMMdd]",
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
    "sourceColumnData": [
       {"name": "name", "type": "VARCHAR"},
       {"name": "l_date", "type": "VARCHAR", "partition": true}
    ],
    "targetDB":"bdi",
    "targetTable":"user_new",
    "targetType":"HIVE",
    "targetColumnData": [
       {"name": "hr", "type": "INT"},
       {"name": "dt", "type": "VARCHAR", "partition": true}
       {"name": "count", "type": "VARCHAR"},
       {"name": "name1", "type": "VARCHAR"}
    ],
    
    "filter": "dt = '2016-08-27'",
    "writerMode": "INSERT",
    "splitBy": "id",
    "mapNum": 4
    }

## 6.2.导入到 HDFS

# 7.EXPORT 任务的参数信息

## 7.1.导出到 MYSQL

## 7.2.导出到 MONGODB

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