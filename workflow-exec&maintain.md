工作流执行，主要目标是完成 "工作流执行、结果查询、日志查询等功能"。

# 1.执行工作流

>说明：手工执行一个工作流包括 "直接运行、补数据" 两种情况，对项目 "有执行权限的用户和项目所有者" 可以发起工作流的执行。这个工作流必须是配置过的。

    POST     /executors
    Parameters: projectName={projectName}&workflowName={workflowName}&schedule={schedule}&execType={execType}&nodeName={nodeName}&nodeDep={nodeDep}&notifyType={notifyType}&notifyMails={notifyMails}&timeout={timeout}

    Response:
    Status: 200 OK
    {
      "execIds": [1379, 1378, 1377]
    }

参数说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| projectName | string | 是 | 项目名称 | |
| workflowName | string | 是 | 工作流名称 | |
| schedule | jsonObject | 否 | 调度周期信息 | 补数据场景使用，见: [[调度参数说明|scheduler#toc0]] |
| execType | enum | 是 | 运行类型 | `DIRECT`-直接运行, `COMPLEMENT_DATA`-补数据 |
| nodeName | string | 否 | 节点名称 | 表示执行的节点名称, 为空表示执行所有的工作流 |
| nodeDep | enum | 否 | 节点依赖类型 | `NODE_ONLY`-仅节点，`NODE_POST`-节点及后续，`NODE_PRE`-节点及前续，默认是 `NODE_ONLY` |
| notifyType | enum | 否 | 报警类型 | |
| notifyMails | jsonArray | 否 | 报警邮箱列表 | |
| timeout | int | 否 | 超时时间 | 单位: 秒, 默认为: 1800, 有效值 (0, 43200] |

返回说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| execIds | jsonArray | 是 | 执行 ID，可能是多个 | |

# 2.直接执行工作流

>说明：直接执行一个工作流，运行的时候，会提交工作流的信息，如果工作流名称已经存在，则会报错，必须是不存在的。对项目 "有执行权限的用户和项目所有者" 可以发起工作流的运行。**需要特别注意的是，这种方式执行的工作流，后面是没有办法对其进行修改的，另外其日志在超过 24 小时后不保证有效**，另外要注意的是**这里不支持长任务**。

    POST     /executors/direct
    Content-Type 使用：multipart/form-data
    Parameters: projectName={projectName}&workflowName={workflowName}&proxyUser={proxyUser}&queue={queueName}&data={data}&file={zipfile}&notifyType={notifyType}&notifyMails={notifyMails}&timeout={timeout}&extras={extras}

    Response:
    Status: 200 OK
    {
      "execId": 1379
    }

**注意，data 和 file 必须至少存在一个，都存在则会 file 有效**

# 3.查询任务运行情况

>说明：查询任务的运行情况，所属项目 "有执行权限的用户和项目所有者可以查询"。

    GET  /executors?
    Parameters: startDate={startDate}&endDate={endDate}&projectName={projectName}&workflowName={workflowName}&status={status}&from={from}&size={size}

    Response:
    Status: 200 OK
    {
      "total": 123,
      "length": 10,
      "executions": [
        {
          "execId": 111,
          "projectName": "the name of project",
          "workflowName": "the name of workflow",
          "execType": "DIRECT",
          "submitTime": 1468391778000,
          "startTime": 1468391778000,
          "endTime": 1468391778000,
          "duration": 654,
          "submitUser": "the user of submit workflow",
          "proxyUser": "bdi",
          "queue": "myqueue",
          "status": 2,
          "owner": "the owner of the workflow",
          "extras": {...}
        }
      ]
    }

参数说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| startDate | long | 是 | 起始时间 | 按照任务的提交时间计算 |
| endDate | long | 是 | 结束时间 | 按照任务的结束时间计算, 时间跨度有效取值范围为 (0, 30] |
| projectName | string | 是 | 项目名称 | |
| workflowName | jsonArray\<string\> | 否 | 工作流名称数组 | |
| status | jsonArray\<int\> | 否 | 默认全部查询 |
| from | int | 否 | 起始记录行 | 默认为 0 |
| size | int | 否 | 请求记录数 | 默认为 100, 有效值 (0,1000] |

返回说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| total | int | 是 | 记录总数 |  |
| length | int | 是 | 当前记录数 |  |
| executions | jsonArray | 是 | 具体的执行结果，是一个 jsonArray |  |

executions 说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| execId | int | 是 | 执行的 id |  |
| projectName | string | 是 | 项目名称 | |
| workflowName | string | 是 | 工作流名称 | |
| execType | enum | 是 | 执行类型 | |
| submitTime | long | 是 | 提交的起始时间 | |
| startTime | long | 是 | 执行的起始时间 | |
| endTime | long | 否 | 执行的结束时间 | |
| duration | int | 否 | 运行时长（单位为: 秒） | |
| submitUser | string | 是 | 提交用户名称 | |
| proxyUser | string | 是 | 执行的代理用户 | |
| queue | string | 是 | 执行的队列 | |
| status | int | 否 | 运行状态 | |
| owner | string | 是 | 工作流的 owner | |
| extras | jsonObject | 否 | 扩展信息 | 工作流上传的扩展信息 |

# 4.查询具体某个任务的运行情况

>说明：查询任务的运行情况，所属项目 "有执行权限的用户和项目所有者可以查询"。

    GET  /executors/:execId

    Response:
    Status: 200 OK
    [
      {
        "execId": 111,
        "projectName": "the name of project",
        "workflowName": "the name of workflow",
        "execType": "DIRECT",
        "submitTime": 1468391778000,
        "startTime": 1468391778000,
        "endTime": 1468391778000,
        "duration": 654,
        "submitUser": "the user of submit workflow",
        "proxyUser": "bdi",
        "queue": "myqueue",
        "status": 2,
        "owner": "the owner of the workflow",
        "data": {
            "nodes": [{
                "name": "node1",
                "desc": "run mapreduce task",
                "type": "MR",
                "startTime": 1468391778000, 
                "endTime": 1468391791000, 
                "parameter": {...},
                "duration": 13, 
                "status": 1, 
                "logLinks": ["http://...", "http://..."],
                "jobId": "mr_12345",
                "dep": ["nodex", "nodey"],
                "extras": {...}
              }
            ],
            "userDefParams": [{
                "prop": "year",
                "value": "$[yyyy]"
              }]
        },
        "extras": {...}
      }
    ]

data/nodes 说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| name | string | 是 | 节点名称 |  |
| type | string | 是 | 节点的 job 类型 | 参见: [[任务描述| node desc]]  |
| startTime | long | 否 | 起始时间 |  |
| endTime | long | 否 | 结束时间 |  |
| duration | int | 否 | 持续时间 | |
| status | int | 否 | 节点运行状态 | |
| logLinks | jsonArray\<string\> | 否 | 对应 hadoop/spark 的日志链接 | |
| jobId | string | 否 | 日志 id | 用于查询日志 |
| parameter |jsonObject | 否 | 节点详细参数| 节点详细参数 |
| extras | jsonObject | 否 | 扩展信息 | 节点上传的扩展信息 |

# 5.查询日志信息

>说明：查询节点的运行日志，所属项目 "有执行权限的用户和项目所有者可以查询"。

    GET /executors/:jobId/logs
    Parameters: from={from}&size={size}

    Response:
    Status: 200 OK
    {
      "total": 121,
      "length": 10,
      "took": 15,
      "content": ["[INFO]...", "[ERROR]..."]
    }

返回参数说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| total | int | 是 | 总的日志数，行数 |  |
| length | int | 是 | 日志长度 |  |
| took | int | 是 | 查询时长，单位（ms），可以忽略 |  |
| content | jsonArray\<string\> | 否 | 日志信息，每条记录是一个字符串 | |

# 6.停止运行

>说明：停止某个正在运行的任务，所属项目 "有执行权限的用户和项目所有者可以 `kill` 正在运行的任务"。

    POST    /executors/:execId/kill
   
    Response:
    Status: 200 OK

# 7.执行即席查询

> 说明：直接执行一个即席查询，对项目 "有执行权限的用户和项目所有者" 可以直接运行。并可以获取结果。

    POST     /projects/:project-name/adHoc
    Parameters: stms={stms}&limit={limit}&proxyUser={proxyUser}&queue={queueName}&notifyType={notifyType}&notifyMails={notifyMails}&udfs={udfs}&timeout={timeout}

    Response:
    Status: 200 OK
    {
      "execId": 1379
    }

参数说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| stms | string | 是 | 具体的执行语句，多个语句之间以 `;` 分隔 | |
| limit | int | 否 | 查询结果数| 默认为：1000, 有效值 (0,5000] |
| proxyUser | string | 是 | 执行的代理用户 | |
| queue | string | 是 | 执行的队列 | |
| udfs | jsonArray | 否 | 用到的用户自定义函数 | 参考: [[任务描述| node desc]] 中涉及的 udfs |
| timeout | int | 否 | 超时时间 | 单位: 秒, 默认为: 1800, 有效值 (0, 14400] |

# 8.获取即席查询日志

> 说明：获取即席查询的日志，对项目 "有执行权限的用户和项目所有者" 可以获取即席查询日志。

    GET /adHoc/:execId/logs?
    Parameters: index={index}&from={from}&size={size}

    Response:
    Status: 200 OK
    {
      "status": 0,
      "lastSql": false,
      "hasResult": false,
      "logContent": null
    }

参数说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| index | int | 是 | sql 的序号 | |
| from | int | 否 | 起始记录行（注意：不是页行）| 默认 0, 有效值 (0, max-int] |
| size | int | 否 | 请求多少个日志 | 默认是：100, 有效值 (0, 1000] |

返回说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| status | int | 是 | 任务状态，根据状态决定下次的访问 | |
| lastSql | bool | 是 | 是否是最后一条 SQL |  |
| hasResult | bool | 是 | 是否已经有结果了 |  |
| logContent | jsonObject | 否 | 日志信息 |  |

# 9.获取即席查询结果

> 说明：获取即席查询的日志，对项目 "有执行权限的用户和项目所有者" 可以获取即席查询日志。

    GET /adHoc/:execId/result?
    Parameters: index={index}
      
    Response:
    Status: 200 OK
    {
      "startTime": 1468391778000,
      "endTime": 1468391778000,
      "stm": "show tables",
      "results": {
        "titles": ["tab_name"],
        "values":[
          ["bdi_mid_app_error"],
          ["bdi_mid_app_error_new"]
        ]
      }
    }

参数说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| index | int | 是 | sql 的序号 | |

返回说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| startTime | long | 是 | 起始时间 |  |
| endTime | long | 是 | 结束时间 |  |
| stm | string | 是 | 具体的语句 |  |
| results | jsonObject | 是 | 执行的返回结果 |  |

results 说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| titles | long | 否 | 查询出来的 title |  |
| values | jsonObject | 否 | 查询出来的 title 对应 value |  |

# 10.停止即席查询运行

>说明：停止某个正在运行的即席查询，所属项目 "有执行权限的用户和项目所有者可以 `kill` 正在运行的即席查询"。

    POST    /adHoc/:execId/kill
   
    Response:
    Status: 200 OK

# 11.执行流任务

> 说明：直接执行一个流任务，对项目 "有写和执行权限的用户和项目所有者" 可以直接运行。注意运行的时候，流任务必须是没有运行的才可以，需要先停止。

    POST  /executor/streaming/:name
    Parameters: projectName={projectName}&proxyUser={proxyUser}&queue={queueName}&node={node}&userDefParams={userDefParams}&notifyType={notifyType}&notifyMails={notifyMails}&extras={extras}

    Response:
    Status: 200 OK

参数说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| projectName | string | 是 | 项目名称 | |
| proxyUser | string | 是 | 代理用户名称 | |
| queue | string | 是 | 执行队列 | |
| node | string | 是 | 流任务节点信息 | node 的配置见：[[任务描述|node desc]] |
| userDefParams | jsonArray | 否 | 自定义参数配置 | 为 json 数组，关于自定义参数相关内容，详见：[[参数说明|parameter desc]] |
| notifyType | enum | 否 | 报警类型 | |
| notifyMails | jsonArray | 否 | 报警邮箱列表 | |
| extras | jsonObject | 否 | 结点扩展信息 | 为 json 对象，实际运行不会解析该参数 |

# 12.查询流任务

> 说明：查询一个流任务的执行，对项目 "有读权限的用户和项目所有者" 可以查询流任务的运行。

    GET /streaming/:name

    Response:
    Status: 200 OK
    {
      "logLink": "application_1494488429167_0036"
    }

# 13.停止流任务

> 说明：停止一个流任务的执行，对项目 "有写和执行权限的用户和项目所有者" 可以停止流任务的运行。

    POST /streaming/:name/kill

    Response:
    Status: 200 OK

# 14.删除流任务

> 说明：删除一个流任务的执行，对项目 "有写和执行权限的用户和项目所有者" 可以删除流任务的运行，删除前需要确保任务已经停止。

    DELETE /streaming/:name

    Response:
    Status: 200 OK

# 任务状态说明

* 0: 表示初始化
* 1: 依赖任务中
* 2: 依赖资源中
* 3: 正在运行
* 4: 运行成功
* 5: 被 `kill` 掉
* 6: 运行失败
* 7: 依赖失败

# 运行方式说明

* DIRECT: 直接运行
* SCHEDULER: 调度运行
* COMPLEMENT_DATA: 补数据