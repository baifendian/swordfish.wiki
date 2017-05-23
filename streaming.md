# 1.创建流任务

> 说明：直接执行一个流任务，对项目 "有写和执行权限的用户和项目所有者" 可以直接运行。注意运行的时候，流任务必须是没有运行的才可以，需要先停止。如果流任务不存在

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

# 2.修改并创建流任务

# 3.修改流任务

# 4.查询流任务信息

> 说明：查询一个流任务的执行，对项目 "有读权限的用户和项目所有者" 可以查询流任务的运行。

    GET /streaming/:name

    Response:
    Status: 200 OK
    {
      "logLink": "application_1494488429167_0036"
    }

# 5.删除流任务

# 6.执行流任务

# 7.停止流任务

> 说明：停止一个流任务的执行，对项目 "有写和执行权限的用户和项目所有者" 可以停止流任务的运行。

    POST /streamg/:name/kill

    Response:
    Status: 200 OK

# 8.查看流任务
## 8.1.查询项目下所有流任务

## 8.2.查询项目下单个流任务详情



> 说明：删除一个流任务的执行，对项目 "有写和执行权限的用户和项目所有者" 可以删除流任务的运行，删除前需要确保任务已经停止。

    DELETE /streaming/:name

    Response:
    Status: 200 OK