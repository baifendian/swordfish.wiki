这里主要涉及到工作流的调度配置相关的 API。

# 1.增加调度配置

>说明：对该工作流所属项目 "有执行权限的用户和项目所有者" 可以配置调度信息。

    POST    /projects/:project-name/workflows/:workflow-name/schedules
    Parameters: schedule={schedule}&notifyType={notifyType}&maxTryTimes={maxTryTimes}&failurePolicy={failurePolicy}&depWorkflows={depWorkflows}&depPolicy={depPolicy}&timeout={timeout}
      
    Response:
    Status: 201 Created
    {
      "id": 111,
      "projectName":"bdi",
      "workflowName": "bdi_base_workflow",
      "schedule": {
                     "startDate": 1468391778,
                     "endDate": null,
                     "type": 2,
                     "startTime": "02:00:00",
                     "endTime": "09:00:00",
                     "crontab":"0 8 * * * * ?"
                  }
       "desc":"schedule desc",
       "notifyType": "FAILURE",
       "maxTryTimes": 2,
       "failurePolicy": "END",
       "depWorkflows": [{"projectId":"xxx", "workflowId":"yyy"}, ...],
       "depPolicy": "NO_DEP_PRE",
       "timeout": 3600
      "createTime": 1468391778,
      "modifyTime": 1468391778,
      "owner": "bdi_user"
    }

请求参数：
| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| schedule | jsonObject | 是 | 调度周期信息 | | 
| notifyType | enum | 否 | 报警类型 | `SUCCESS`-成功发，`FAILURE`-失败发，`ALL`-成功或失败都发，`NONE`-或者都不发, 注意大小写不敏感 |
| maxTryTimes | int | 否 | 失败重试次数 | 如果为 1 表示就运行一次, 默认为 1, 不重试 |
| failurePolicy | enum | 否 | 失败之后的策略 | 是停止所有的 node 运行，还是说 `CONTINUE`-尽量执行 。默认是 `END` 停止运行 |
| depWorkflows | jsonArray | 否 | 工作流的依赖关系 | 默认没有依赖 示例：`[{"projectId":"xxx", "workflowId":"yyy"}, ...]` |
| depPolicy | string | 否 | 工作流依赖执行的策略 | 默认是 `NO_DEP_PRE`，不依赖上一调度周期，可以取 `DEP_PRE` |
| timeout|int| 否 | 超时时间，超时则发邮件 秒 |  |

schedule 参数说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| startDate|long|是|调度的起始时间|秒时间戳 |
| endDate|long|否|调度的结束时间|秒时间戳 |
| type|ENUM|是|调度系统-调度周期类型（调度周期）| 
| startTime|datetime|否|开始执行时段|HH:mm:ss |
| endTime|datetime|否|结束时段( 小时和分调度有值，其他为空)|HH:mm:ss |
| crontab|string|是|定时调度配置|quartz格式 0 8 * * * * ? |

# 2.修改调度配置
>说明：对该workflow所属项目有执行权限的用户和项目所有者可以修改调度配置，下线状态才能修改调度配置。这里统一使用新增调度配置的功能来处理
 
    PUT /schedules/:id
 
    Response:
    Status: 200 OK
请求和返回同上。

# 3.查询调度配置
>说明：对该workflow所属项目有查看权限的用户和项目所有者可以查看调度配置信息

    GET /schedules
      
    Response:
    Status: 200 OK
    [
    {
      "id": 111,
      "workflowId": 22,
      "schedule": {
                     "startDate": 1468391778,
                     "endDate": null,
                     "type": 2,
                     "startTime": "02:00:00",
                     "endTime": "09:00:00",
                     "crontab":"0 8 * * * * ?"
                  }
       "desc":"schedule desc",
       "successEmails": false,
       "failureEmails": true,
       "maxTryTimes": 2,
       "failurePolicy": "END",
       "depWorkflows": [{"projectId":"xxx", "workflowId":"yyy"}, ...],
       "depPolicy": "NO_DEP_PRE",
       "timeout": 3600
      "createTime": 1468391778,
      "modifyTime": 1468391778,
      "owner": "bdi_user"
    }
    ]
    
# 4.调度上线
>说明：对该workflow所属项目有执行权限的用户和项目所有者可将workflow调度上线，注意需配置了调度信息才能上线
将workflow上线

    POST    /schedules/online?workflowId=
  
    Response:
    Status: 200 OK

# 5.调度下线
>说明：对该workflow所属项目有执行权限的用户和项目所有者可以将workflow调度下线，调度下线时如果当时该workflow在运行，不会停止该workflow，只是修改状态。
注意已上线workflow才能进行下线操作

    POST    /schedules/offline?workflowId=
  
    Response:
    Status: 200 OK

# 6.获取即席查询结果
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

#9. 获取即席查询日志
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
#1. 手工调度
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


#2. 调度停止
>说明：对该workflow所属项目有执行权限的用户和项目所有者可以kill正在运行的workflow

    POST    /executors/:id/kill
   
    Response:
    Status: 200 OK
