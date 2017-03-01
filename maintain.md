#1. 查询workflow运行情况
>说明：用户可以查看到有查看权限的workflow
查询workflow的运行历史

    GET  /executors?startDate=1468339200&endDate=1468339200
      
    Response:
    Status: 200 OK
    [
    {
      "id": 111,
      "workflowName":"bdi_base",
      "status":2
      "status": "SUCCESS",
      "proxyUser":"bdi",
      "runDate": 1468339200,
      "submitTime": 1468391778,
      "startTime": 1468391778,
      "endTime": 1468391778,
      "projectName": "the name of project",
      "owner": "bdi_user"
    }
    ]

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
