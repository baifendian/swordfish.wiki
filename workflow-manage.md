# 术语解释
* 工作流(workflow): 一个工作流是一个 DAG 图，每个结点表示一个具体的任务。
* 结点(node): 执行的最小单元，一个结点代表了一个 task，这个 task 可能是 mr/shell/spark 等任务类型。

# 相关说明
资源、数据源有项目级、workflow 级和 node 级。
注意：需保证资源文件名，数据源名，各 node 与其 workflow 和项目中不存在重名。

* 资源使用方式说明：为方便开发人员使用各类资源文件，使 workflow 配置开发与实际开发差别不大，开发人员在配置时直接使用资源文件名(不带目录，项目级为资源名称，其他级别为上传文件的实际文件名)。
    *  MR作业：配置中的主jar包直接配置 jar 文件名，如：format.jar
    *  hive作业：hive作业引入第三方jar包时：add jar bdiUdf.jar;
    *  shell作业：shell作业执行其他shell脚本，代码中写：exec env.sh 
* 自定义参数使用说明：在代码中使用${input_path}这样来描述。
* 数据源使用说明：由于数据源这部分需与节点关系比较紧密，目前先考虑如下场景，数据源参数通过命令行参数传入，传入格式为json字符串。在node节点配置时配置为如下格式:${datasource:数据源名},如${datasource:bdi_db} 

# 1.workflow 创建

>说明：新增一个workflow到调度系统，不包含调度周期的配置。对应项目有修改权限的用户和项目所有者可以创建。

    POST    /workflows
    Parameters: name={name}&projectName={projectName}&proxyUser={proxyUser}&mailGroups={mailGroups}&file={zipfile}
    内容上传的 Content-Type 使用：multipart/form-data
     
    Response:
    Status: 201 Created
    {
      "name": "bdi_base_workflow",
      "desc": "bdi 基础数据加工工作流",
      "projectName": "bdi",
      "nodes": [...],
      "proxyUser": "bdi",
      "mailGroups": "test1@baifendian.com,test2@baifendian.com",
      "resources":[...],
      "datasources": [...],
      "userDefinedParams": [{"basePath":"xxxx"}, {"outputBasePath":""}],
      "createTime": 1468391778,
      "modifyTime": 1468391778,
      "owner": "bdi_user"
    }

 
请求参数：

|参数|类型|是否必选|描述|说明|
|:---------:|:---------:|:---------:|:---------:|:---------|
|name|string|是|workflow的名称|项目下保证唯一|
|projectName|string|是|项目名称||
|proxyUser|string|是|代理运行的用户|检查：查看该代理用户是否在提交用户配置的代理范围内|
|file|binary|否|压缩文件|里面存放workflow相关的定义文件workflow.json和资源文件|

上传的file的格式和目录规范为
文件格式为zip压缩文件格式
里面的目录为
workflow.json
<workflow级别的资源文件>
<node目录-以node名作为目录名>
     <node目录内存放各个node级别的资源文件>
参考示例如下
  
workflow.json文件格式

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

# 2.workflow 修改

>说明：对应项目有修改权限的用户和项目所有者能够修改。(根据workflow名来确定唯一性是不是修改也不用了)

    PUT  /workflows/:workflowname
    Content-Type 使用：multipart/form-data
  
    Response:
    Status: 200 OK
请求和返回同上。

# 3.workflow 删除

>说明：删除操作会将workflow、node和workflow调度信息全部删除。对应项目有修改权限的用户和项目所有者

    DELETE  /workflows/:workflowname
  
    Response:
    Status: 204 No Content

# 4.workflow 查询
>说明：对应项目有查看权限的用户和项目所有者能够查询。

## 4.1.查询项目下所有 workflow

    GET /workflows
  
    Response:
    Status: 200 OK
    [
    {
      "name": "bdi_base_workflow",
      "desc": "bdi基础数据加工工作流",
      "projectName": "bdi",
      "nodes": ["node1","node5"],
      "proxyUser": "bdi",
      "mailGroups": "test1@baifendian.com,test2@baifendian.com",
      "resources":["aaa.jar","mrCount.jar"],
      "datasources": ["bdi_db"],
      "userDefinedParams":[{"basePath":"xxxx"},{"outputBasePath":""}],
      "createTime": 1468391778，
      "modifyTime": 1468391778,
      "owner": "bdi_user"
    }
    ]

## 4.2.查询 workflow 下的节点信息

    GET /workflows/:id/nodes
      
    Response:
    Status: 200 OK
    [
    {
      "name":"raw_input_dt1",
      "type": "HQL",
      "desc":"raw_input_dt1加工处理",
      "param":{"value":"insert into raw_input_dt1(partition='2017-02-16') select * from raw_input_dt0 where l_date='2017-02-16'"},
      "depNodes": ["raw_input_dt0"],
      "inputTables": ["raw_input_dt0"],
      "outputTables":["raw_input_dt1"],
      "createTime": 1468391778,
      "modifyTime": 1468391778
      }
    ]

# 5.单个资源文件的下载
>说明：根据 workflow id 和文件名保证唯一性，对项目有查看权限的用户或所有者能够查看。

    GET /download?projects=projectname&filename=filename
    GET /download?workflows=projectname&filename=filename
    GET /download?nodes=projectname&filename=filename
      
    Response:
    Status: 200 OK