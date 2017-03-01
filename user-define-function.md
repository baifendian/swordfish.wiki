为方便hive自定义函数的管理，避免开发人员在各自的作业中都需写加载jar和创建临时函数的sql，同时也方便了即席查询的使用。这里提供统一管理hive自定义函数的功能。目前只支持在项目级别定义hive自定义函数
# 1. 新建自定义函数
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
|:-----------:|:-----------:|:-----------:|:-----------:|:-----------:|
|projectId|int|是|项目id||
|name|string|是|函数名称|项目下全局唯一|
|className|string|否|类名|包含主函数的类|
|resourceName|string|是|资源名| |
|command |string|是|函数命令| |
|desc|string|否|参数说明| |
|feature|string|是|函数用途| |


#2. 修改自定义函数
>说明：修改项目的自定义函数，需对项目有修改权限或项目所有者才能调用。 函数名不能修改

    PUT /projects/:projectname/functions/:functionname
      
    Response:
    Status: 200 OK

请求和返回同上。

#3. 删除自定义函数
>说明：删除项目的自定义函数，需对项目有修改权限或项目所有者才能调用。

    DELETE   /projects/:projectname/functions/:functionname
      
    Response:
    Status: 204 No Content
 
#4. 查看自定义函数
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

 
 