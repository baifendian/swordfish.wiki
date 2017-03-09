本文档主要说明当前系统支持的任务类型及其相关协议。

当前支持的任务类型包括：

* mr: map-reduce
* hql: hive-sql
* presto
* spark: spark 批任务
* spark-streaming: spark 流任务
* shell: 
* import: 指的是将 关系型/Nosql 数据库导入到 Hive/HDFS 的过程
* export: 与 `import` 相反
* upload: 本地文件上传到 Hive/HDFS 中
* virtual: 无实际意义，用于做节点间的依赖同步

# 1.mr 任务的参数信息

>说明：这里描述了 map-reduce 对应的配置参数信息。

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| mainClass | string | 是 | 主函数的 class | 使用 class 的完全限定名 |
| mainJar | jsonObject | 是 | 主 jar 包 | jar 包文件名称 |
| args | string | 否 | 命令行参数信息 | **这里支持变量替换** |
| properties | jsonObject | 否 | 配置参数信息 | 这里对应 -D |
| files | jsonArray | 否 | 引用的文件名列表 | 这里对应 -files |
| archives | jsonArray | 否 | 引用的压缩包资源名列表 | 这里对应 -archives |
| libJars | jsonArray | 否 | 引用的 jar 包列表 | 这里对应 -libjars |

mainJar 及 libJars 数组中每个元素说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| scope | enum | 否 | 资源域 | 可取值有 `project`-表示项目级别的资源，`workflow`-表示工作流级别的资源 | 默认为 `project` |
| res | string | 是 | 资源名称 | 如果 `scope` 是 `project`, 会根据 `res` 取项目级别的资源，如果是 `workflow`，直接引用的是本地的文件 |

properties 说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| prop | string | 是 | 参数 key | |
| value | string | 是 | 参数 value | |

files/archives 说明：

>由于其为 jsonArray 格式，我们这里描述的是其每个元素的定义。

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| scope | enum | 否 | 资源域 | 参考 `jarFile` 中说明 | |
| res | string | 是 | 资源名称 | 参考 `jarFile` 中说明 |
| alias | string | 否 | 资源别名 | |

为了说明系统功能，有两个假设：

1. 假设我们上传了项目级资源 `wordcount-examples.jar`, `ABC.conf`, `JOB.zip` （注意项目级资源是没有路径信息的）
2. 假设在该节点所在的工作流中，有工作流级资源 `lib/tokenizer-0.1.jar`, `conf/HEL.conf` （注意工作流级资源是通过路径进行引用的）

配置示例：

    {
      "mainClass": "com.baifendian.mr.WordCount",
      "mainJar": {
          "scope": "project", // project level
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
          "scope": "workflow", // workflow level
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
          "scope": "workflow", 
          "res": "lib/tokenizer-0.1.jar"
        }
      ]
    }

对上面的配置，系统会下载项目的文件以及工作流的文件到本地（如果有冲突会报错），这里会下载：

    ABC.conf
    conf/HEL.conf
    lib/tokenizer-0.1.jar
    JOB.zip

上面的配置生成的语句为：

    hadoop jar wordcount-examples.jar wordcount -Dwordcount.case.sensitive=true -Dstopwords=the,who,a,then -files ABC.conf#aa,conf/HEL.conf#hh -libjars lib/tokenizer-0.1.jar -archives JOB.zip#jj /user/joe/wordcount/input /user/joe/wordcount/output

# 2.hql 任务的参数信息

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
| class | string | 是 | 类名称 | |
| libJar | jsonObject | 是 | 依赖的 jar 包 | 结构和上面的 `mainJar` 一致 |

示例如下：

    {
      "sql": "xxx", 
      "udfs": [{
          "func": "upper",
          "class": "com.baifendian.example.UpperUtils",
          "libJar": {
            "scope": "project",
            "res": "upper-0.1.jar"
          }
        }
    }

# 3.presto 任务的参数信息

**待定**

# 4.spark 任务的参数信息

# 5.spark-streaming 任务的参数信息

# 6.shell 任务的参数信息

# 7.import 任务的参数信息

# 8.export 任务的参数信息

# 9.upload 任务的参数信息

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

 1. 新建自定义函数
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


2. 修改自定义函数
>说明：修改项目的自定义函数，需对项目有修改权限或项目所有者才能调用。 函数名不能修改

    PUT /projects/:projectname/functions/:functionname
      
    Response:
    Status: 200 OK

请求和返回同上。

3. 删除自定义函数
>说明：删除项目的自定义函数，需对项目有修改权限或项目所有者才能调用。

    DELETE   /projects/:projectname/functions/:functionname
      
    Response:
    Status: 204 No Content
 
4. 查看自定义函数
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