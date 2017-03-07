工作流执行，主要目标是完成 "工作流执行、结果查询、日志查询等功能"。

# 1.执行工作流

>说明：手工执行一个工作流包括 "直接运行、补数据" 两种情况，对项目 "有执行权限的用户和项目所有者" 可以发起工作流的调度。这个工作流必须是配置过的。

    POST     /executors
    Parameters: projectName={projectName}&workflowName={workflowName}&schedule={schedule}&nodeName={nodeName}&execType={execType}

    Response:
    Status: 200 OK
    {
      "execIds": [1379, 1378, 1377]
    }

参数说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| projectName | string | 是 | 项目名称 | |
| workflowName | string | 是 | 工作流名称 | |
| schedule | jsonObject | 否 | 调度周期信息 | 补数据场景使用，见: [[调度参数说明|scheduler#toc0]] |
| nodeName | string | 否 | 节点名称 | 表示执行的节点名称 |
| execType | enum | 否 | 执行类型 | `NODE_ONLY`-仅节点，`NODE_POST`-节点及后续，`NODE_PRE`-节点及前续 |

返回说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| execIds | jsonArray | 是 | 执行 ID，可能是多个 | |

# 2.直接执行工作流

> 说明：直接执行一个工作流，对项目 "有执行权限的用户和项目所有者" 可以直接运行。直接运行一个工作流的时候，直接传入工作流的 DAG 以及相关资源即可。直接运行的时候，不会覆盖已有的工作流。

    POST     /adHoc-executors
    Content-Type 使用：multipart/form-data
    Parameters: projectName={projectName}&workflowName={workflowName}&proxyUser={proxyUser}&data={data}&file={zipfile}

    Response:
    Status: 200 OK
    {
      "execId": 1379
    }

# 3.执行即席查询

> 说明：直接执行一个即席查询，对项目 "有执行权限的用户和项目所有者" 可以直接运行。并可以获取结果。

    POST     /adHoc
    Parameters: stms={stms}&number={number}&proxyUser={proxyUser}

    Response:
    Status: 200 OK
    {
      "execId": 1379
    }

# 4.获取即席查询日志
    GET /adHoc/:execId/log?
    Parameters: index={index}&from={from}&size={size}

    Response:
    Status: 200 OK
    {
        "status":0,
        "lastSql":false,
        "hasResult":false,
        "logContent":null
    }

参数说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| index | int | 是 | sql 的序号 | |
| from | int | 是 | 起始记录行（注意：不是页行）| |
| size | int | 否 | 默认是：100，请求多少个日志 | |

返回说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| status | long | 是 | 任务状态，根据状态决定下次的访问 | |
| lastSql | boolean | 是 | 是否是最后一条 SQL |  |
| hasResult | boolean | 是 | 是否已经有结果了 |  |
| logContent | jsonObject | 否 | 起始时间 |  |

logContent 说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| total | long | 是 | 总的日志数，行数 |  |
| length | boolean | 是 | 日志长度 |  |
| took | jsonObject | 是 | 查询时长，单位（ms），可以忽略 |  |
| content | jsonArray\<String\> | 否 | 日志信息，每条记录是一个字符串 | |

# 5.获取即席查询结果

    GET /adHoc/:execId/result?
    Parameters: index={index}
      
    Response:
    Status: 200 OK
    {
      "data": {
        "startTime": 1468391778,
        "endTime": 1468391778,
        "results": {
          "stm": "show tables",
          "titles": ["tab_name"],
          "values":[
            ["bdi_mid_app_error"],
            ["bdi_mid_app_error_new"]
          ]
        }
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
| results | jsonObject | 是 | 执行的返回结果 |  |

# 6.查询所有工作流运行情况

>说明：查询任务的运行情况，所属项目 "有执行权限的用户和项目所有者可以查询"。

    GET  /executors?
    Parameters: startDate={startDate}&endDate={endDate}&projectName={projectName}&status={status}&from={from}&size={size}

    Response:
    Status: 200 OK
    [
      {
        "id": 111,
        "projectName": "the name of project",
        "workflowName": "the name of workflow",
        "status": 2,
        "proxyUser": "bdi",
        "runDate": 1468339200,
        "submitTime": 1468391778,
        "startTime": 1468391778,
        "endTime": 1468391778,
        "owner": "bdi_user"
      }
    ]

参数说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| index | int | 是 | sql 的序号 | |

返回说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| startTime | long | 是 | 起始时间 |  |
| endTime | long | 是 | 结束时间 |  |
| results | jsonObject | 是 | 执行的返回结果 |  |

# 7.查询具体某个工作流运行情况

>说明：查询任务的运行情况，所属项目 "有执行权限的用户和项目所有者可以查询"。

    GET  /executors?
    Parameters: startDate={startDate}&endDate={endDate}&projectName={projectName}&status={status}&from={from}&size={size}

    Response:
    Status: 200 OK
    [
      {
        "id": 111,
        "projectName": "the name of project",
        "workflowName": "the name of workflow",
        "status": 2,
        "proxyUser": "bdi",
        "runDate": 1468339200,
        "submitTime": 1468391778,
        "startTime": 1468391778,
        "endTime": 1468391778,
        "owner": "bdi_user"
      }
    ]

参数说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| index | int | 是 | sql 的序号 | |

返回说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| startTime | long | 是 | 起始时间 |  |
| endTime | long | 是 | 结束时间 |  |
| results | jsonObject | 是 | 执行的返回结果 |  |

# 8.停止运行

>说明：停止某个正在运行的任务，所属项目 "有执行权限的用户和项目所有者可以 `kill` 正在运行的任务"。

    POST    /executors/:execId/kill
   
    Response:
    Status: 200 OK


#2. 查询一个 workflow 的 node 的运行详情
>说明：用户需对此workflow有查看权限
查询一个workflow下一次调度周期内所有node执行的情况

    GET /executors/:id/execnodes
      
    Response:
    Status: 200 OK
    [
    {
      "workflowName":"bdi_base",
      "nodeName":"node1",
      "status":"SUCCESS",
      "proxyUser":"bdi",
      "startTime": 1468391778,
      "endTime": 1468391778,
      "projectName": "the name of project",
      "owner": "bdi_user"
    }
    ]

#3. 查询日志信息
>说明：用户需对此workflow有查看权限
查询一个workflow运行的一个node的结果日志

    GET /executors/:id/execnodes/:id/logs
  
    Response:
    Status: 200 OK
    {
     "data":"xxxxxx"
    }

#4. 查询统计当前所有工作流状态
>说明：用户有查看权限的workflow状态汇总
统计目前所有工作流的状态信息

    GET  /executors/stats
      
    Response:
    Status: 200 OK
    {
      "running":10,
      "total":50,
      "wait": 30,
      "success":10,
      "failed": 0
    }
 
#5. 查询单个工作流的历史执行情况
>说明：用户需对此workflow有查看权限
查询一个workflow的所有执行的历史数据，支持天数限制

    GET  /executors/his?projectName={projectName}&workflowName={workflowName}&startDate=1468339200&endDate=1468339200
      
    Response:
    Status: 200 OK
    {
      "runDate":["1468339200"],
      "data":[100]
    }

# 任务状态说明

* 0: 表示初始化
* 1: 依赖任务中
* 2: 依赖资源中
* 3: 正在运行
* 4: 运行成功
* 5: 被 `kill` 掉
* 6: 运行失败