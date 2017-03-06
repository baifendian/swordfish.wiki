# 术语解释
* 工作流(workflow): 一个工作流是一个 DAG 图，每个结点表示一个具体的任务。
* 结点(node): 执行的最小单元，一个结点代表了一个 task，这个 task 可能是 mr/shell/spark/java/import/export 等任务类型。

# 相关说明
资源、数据源有项目级、工作流级。在冲突情况下，工作流级资源 > 项目级资源。

# 1.创建工作流

>说明：对应项目 "有修改权限的用户和项目所有者" 可以创建。新增一个工作流到调度系统，不包含调度周期的配置。

    POST    /projects/:project-name/workflows/:workflow-name
    Parameters: desc={desc}&proxyUser={proxyUser}&data={data}&file={zipfile}
    内容上传的 Content-Type 使用：multipart/form-data
     
    Response:
    Status: 201 Created
    {
      "name": "bdi_base_workflow",
      "desc": "bdi 基础数据加工工作流",
      "projectName": "bdi",
      "data": {
        ...
      },
      "proxyUser": "bdi",
      "createTime": 1468391778,
      "modifyTime": 1468391778,
      "owner": "bdi_user"
    }
 
请求参数：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
|:---------:|:---------:|:---------:|:---------:|:---------|
| proxyUser | string | 是 | 代理运行的用户 | 检查：查看该代理用户是否在提交用户配置的代理范围内 |
| data | jsonObject | 否 | 描述工作流的 json 结构 | |
| file | binary | 否 | 压缩文件 | 里面存放工作流相关的定义文件 workflow.json 和资源文件 |

注意 data 和 file 必须有一个存在，不能两个同时存在。

data 描述了工作流的内容，是采用 json 描述的，如果不希望通过该种方式传递，也可以传一个 file 文件，这个文件包含了工作流的描述，以及相关的资源信息。

我们说一下 data/workflow.json 的描述:
  
|参数|类型|是否必选|描述|说明|
|:---------:|:---------:|:---------:|:---------:|:---------|
|desc|string|否|workflow描述||
|nodes|jsonArray|是|workflow中的所有节点信息|为json数组，其中每项node的配置见：附录#附录-2.任务类型说明|
|resources|jsonArray|否|workflow级别的resources配置|为json数组，其中每项resources的配置见：3.资源管理#3.资源管理-1.新增资源|
|datasources|jsonArray|否|workflow级别的datasources配置|为json数组，其中每项datasources的配置见：4.数据源管理#4.数据源管理-1.新增数据源|
|userDefinedParams|jsonArray|否|workflow级别的自定义参数配置|为json数组，其中每项为kv格式，如：{"basePath":"/opt/hadoop"}|
|notifyType|string|否|报警类型|SUCCESS-成功发，FAILURE-失败发，ALL-成功或失败都发，NONE-或者都不发|
|mailGroups|string|否|报警邮件组|test1@baifendian.com,test2@baifendian.com|

nodes 中每个结点参数描述如下：

|参数|类型|是否必选|描述|说明|
|:---------:|:---------:|:---------:|:---------:|:---------|
|type|enum|是|节点类型|参考：附录#附录-2.任务类型说明|
|name|string|是|节点名称| |
|desc|string|否|节点描述| |
|param|jsonObject|是| 参数配置| json 的参数形式，不同任务类型的值不一样jsonObject|
|depNodes|jsonArray|是|依赖节点|当前节点所依赖的前置节点名列表|
|resources|jsonArray|否|node级别的resources配置|为json数组,其中每项resources的配置见：资源管理-新增资源-请求参数|
|inputTables|varchar(1024)|是|输入表 | 输入表（部分任务需要如mr）jsonArray|
|outputTables|jsonArray(1024)|是|输出表 | 输出表（部分任务需要如mr）jsonArray|

不同的节点类型，param的内容结构不同，详细说明如下：附录#附录-2.任务类型说明

# 2.修改工作流

>说明：对应项目 "有修改权限的用户和项目所有者" 能够修改工作流。

    PUT  /projects/:project-name/workflows/:workflow-name
    Content-Type 使用：multipart/form-data
  
    Response:
    Status: 200 OK

请求和返回同上。

# 3.删除工作流

>说明：对应项目 "有修改权限的用户和项目所有者" 能够删除工作流，删除操作会将工作流的以及调度信息全部删除。

    DELETE  /projects/:project-name/workflows/:workflow-name
  
    Response:
    Status: 204 No Content

# 4.查询工作流

>说明：对应项目 "有查看权限的用户和项目所有者" 能够查询。

## 4.1.查询项目下所有工作流

    GET /projects/:project-name/workflows
  
    Response:
    Status: 200 OK
    [
      {
        "name": "bdi_base_workflow",
        "desc": "bdi基础数据加工工作流",
        "projectName": "bdi",
        "createTime": 1468391778，
        "modifyTime": 1468391778,
        "owner": "bdi_user"
      }
    ]

## 4.2.查询工作流详情

    GET /projects/:project-name/workflows/:workflow-name
      
    Response:
    Status: 200 OK
    [
      {
        "name": "bdi_base_workflow",
        "desc": "bdi基础数据加工工作流",
        "data": {
          ...
        },
        "projectName": "bdi",
        "createTime": 1468391778，
        "modifyTime": 1468391778,
        "owner": "bdi_user"
      }
    ]

# 5.单个资源文件的下载

>说明：下载工作流以及资源信息。

    GET /projects/:project-name/workflows-file/:workflow-name
      
    Response:
    Status: 200 OK