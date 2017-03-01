# 1.新增资源

>说明：增加项目的资源信息，需对项目有修改权限或项目所有者才能调用。

    POST	/projects/:projectname/resources
    Parameters: name={name}&type={type}&desc={desc}&file={binary file data}
    内容上传的 Content-Type 使用：multipart/form-data
 
    Response:
    Status: 201 Created
    {
      "name": "udf.jar",
      "type": "JAR",
      "desc": "udf自定义函数jar",
      "createTime": 1468391778,
      "modifyTime": 1468391778,
      "projectName": "the name of project",
      "owner": "bdi_user"
    }

请求参数：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| name | string | 是 | 资源名称 | 实际保存文件名就是资源名称，同一项目下唯一 |
| type | enum | 是 | 资源类型 | 当前支持: zip, gz, jar |
| desc | string | 否 | 资源描述 | |
| file | binary | 是 | 文件信息 | 表单中类型使用 "file" |

# 2.修改资源

>说明：修改项目的资源信息，需对项目有修改权限或项目所有者才能调用。注意修改时不能修改文件名。

    PUT	/projects/:project-name/resources/:resources-name
 
    Response:
    Status: 200 OK

请求和返回同上。

# 3.删除资源

>说明：项目有修改权限或项目所有者能够调用，同时会删除服务器上保存的资源文件。

    DELETE	 /projects/:projectname/resources/:resourcesname
 
    Response:
    Status: 204 No Content

# 4.查看资源

>说明：项目有查看权限或项目所有者能够查看资源，这里是所有资源。

    GET  /projects/:project-name/resources
 
    Response:
    Status: 200 OK
    [
      {
        "name": "udf.jar",
        "type": "JAR",
        "desc": "udf自定义函数jar",
        "createTime": 1468391778,
        "modifyTime": 1468391778,
        "projectName": "the name of project",
        "owner": "bdi_user"
      }
    ]