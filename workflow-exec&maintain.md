工作流执行，主要目标是完成 "工作流执行、结果查询、日志查询等功能"。

# 1.执行工作流

>说明：手工执行一个工作流包括 "直接运行、补数据" 两种情况，对项目 "有执行权限的用户和项目所有者" 可以发起工作流的调度。这个工作流必须是配置过的。

    POST     /projects/:project-name/workflows/:workflow-name/executors
    Content-Type 使用：multipart/form-data
    Parameters: schedule={schedule}&nodeName={nodeName}&execType={execType}

    Response:
    Status: 200 OK
    {
      "execIds": [1379, 1378, 1377]
    }

参数说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| schedule | jsonObject | 否 | 调度周期信息 | 补数据场景使用，见: [[调度参数说明|scheduler#toc0]] |
| nodeName | string | 否 | 节点名称 | 表示执行的节点名称 |
| execType | enum | 否 | 执行类型 | `NODE_ONLY`-仅节点，`NODE_POST`-节点及后续，`NODE_PRE`-节点及前续 |

返回说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| execIds | jsonArray | 是 | 执行 ID，可能是多个 | |

# 2.直接执行工作流

> 说明：直接执行一个工作流，对项目 "有执行权限的用户和项目所有者" 可以直接运行。直接运行一个工作流的时候，直接传入工作流的 DAG 以及相关资源即可。直接运行的时候，不会覆盖已有的工作流。

    POST     /projects/:project-name/workflows/:workflow-name/adhoc-executors
    Content-Type 使用：multipart/form-data
    Parameters: schedule={schedule}&nodeName={nodeName}&execType={execType}

    Response:
    Status: 200 OK
    {
      "execId": 1379
    }

# 3.执行即席查询

> 说明：直接执行一个即席查询，对项目 "有执行权限的用户和项目所有者" 可以直接运行。并可以获取结果。

    POST     /projects/:project-name/adhoc
    Parameters: sql={schedule}&number={number}

    Response:
    Status: 200 OK
    {
      "execId": 1379
    }

# 4.查询所有工作流运行情况

>说明：

# 5.查询具体某个工作流运行情况

>说明：

# 6.查询日志信息

>说明：

>说明：提交即席查询的用户可以查询

    GET /adHoc/:id/queryExecResult?index=
      
    Response:
    Status: 200 OK
    {
      "data": {
        "startTime": 1468391778,
        "endTime": 1468391778,
        "results":{"stm":"show tables","titles":["tab_name"],"values":[["bdi_mid_app_error"],["bdi_mid_app_error_new"]]}
      }
    }

# 9.获取即席查询日志

>说明：提交即席查询的用户可以查询

    GET /adHoc/:id/queryExecLog?index=
      
    Response:
    Status: 200 OK
    {
        "status":0,
        "lastSql":false,
        "hasResult":false,
        "logContent":null
    }

# 1. 手工调度

>说明：有项目执行权限的用户和项目所有者可以发起对应workflow的手工调度
手工调度功能包括workflow补数处理，workflow运行，node运行(单独运行，开始到节点，节点到结束)，手工调度还支持直接传入workflow配置来运行，即席查询的运行。

    POST     /executors
    Content-Type 使用：multipart/form-data
    Parameters: type={type}&workflowName={workflowName}&schedule={schedule}&proxyUser={proxyUser}&projectName={projectName}
                type={type}&workflowName={workflowName}&proxyUser={proxyUser}&projectName={projectName}
                type={type}&workflowName={workflowName}&nodeName={nodeName}&proxyUser={proxyUser}&projectName={projectName}
                type={type}&file={zipfile}&proxyUser={proxyUser}&projectName={projectName}
    Response:
    Status: 201 Created
    {
      "id": 111,
      "workflowName": "bdi_base_workflow",
      "type": "WORKFLOW",
      "createTime": 1468391778,
      "modifyTime": 1468391778,
      "projectName": "the name of project",
      "proxyUser": "hadoop",
      "owner": "bdi_user"
    }

 
请求参数：

|参数|类型|是否必选|描述|说明|
|:-----------:|:-----------:|:-----------:|:-----------:|:-----------|
|type|enum|是|手工调度的类型| |
|projectName|string|是|项目名| |
|workflowName|string|否|workflow名| |
|nodeName|string|否|节点名| |
|schedule|jsonObject|否|调度配置|schedule 参数说明|
|file|binary|否|workflow定义配置及资源文件zip包|参见：新增workflow部分的file文件格式|
|sqlString|string|否|即席查询的sql||
|proxyUser|string|是|代理用户|检查：代理用户需在提交用户所配置的代理用户的范围内|

type类型：

* 0 - workflowName schedule 必填
* 1- workflowName 必填
* 2-4 workflowName nodeName必填
* 5- workflowCfg 必填
* 6- sqlString必填 

说明：描述手工调度的类型

|取值|名称|描述|
|:---:|:---:|:---:|
|0|WORKFLOW_CYCLE|workflow补数处理|
|1|WORKFLOW|workflow运行|
|2|NODE_ONLY|node单独运行|
|3|NODE_FROM_BEGIN|开始到节点运行|
|4|NODE_TO_END|节点到结束运行|
|5|WORKFLOW_DEFINED|自定义workflow运行|
|6|ADHOC|即席查询|

# 2.调度停止

>说明：对该workflow所属项目有执行权限的用户和项目所有者可以kill正在运行的workflow

    POST    /executors/:id/kill
   
    Response:
    Status: 200 OK
