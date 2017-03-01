# 1.新增用户

>说明：系统管理员才有权限增加用户。代理用户列表支持*，来匹配所有用户。

    POST  /users
    Parameters: name={name}&email={email}&password={password}&phone={phone}&proxyUsers={proxyUsers}
 
    Response:
    Status: 201 Created
    {
      "name": "bdi_user",
      "email": "bdi_user@baifendian.com",
      "password": "xxxxxx",
      "phone": "22222222",
      "proxyUsers": ["hadoop","bdi"],
      "createTime": 1468391778,
      "modifyTime": 1468391778
    }

请求说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| name | string | 是 | 用户名 | 全局唯一 |
| email | string | 是 | 用户邮箱 | .@邮箱 |
| password | string | 是 | 登陆密码 | |
| fullName | string | 否 | 全名 | |
| phone | string | 否 | 用户电话号码 | |
| proxyUsers | jsonArray | 是 | 代理执行用户列表，支持 * 用于全匹配 | |
	
# 2.修改用户

>说明：系统管理员和用户自己有权限修改用户信息，不允许修改用户名，另外用户自己无权限修改proxyUsers信息。

    PATCH	 /users/:username

    Response:
    Status: 200 OK

请求和返回同上。

# 3.删除用户

>说明：系统管理员才有权限修改用户信息。

    DELETE /users/:username

    Response:
    Status: 204 No Content

# 4.查询用户

>说明：系统管理员有权限查询所有用户信息，用户可以查看自己的用户信息。

    GET  /users

    Response:
    Status: 200 OK
    [
      {
        "name": "bdi_user",
        "email": "bdi_user@baifendian.com",
        "password": "xxxxxx",
        "phone": "13876544222",
        "proxyUsers": ["hadoop","bdi"],
        "createTime": 1468391778, 
        "modifyTime": 1468391778
      }
    ]

# 5.用户认证

>说明：登陆才能认证。

    POST  /login
    Parameters: name={name}&password={password}

    Response:
    Status: 201 Created
    {
      "user": {
        "name": "bdi_user",
        "email": "bdi_user@baifendian.com",
        "phone": "22222222",
        "proxyUsers": ["hadoop","bdi"],
        "createTime": 1468391778,
        "modifyTime": 1468391778
      },
      "sessionId": "the session id"
    }

请求说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| name | string | 是 | 登录名 |  |
| password | string | 是 | 登录密码 |  |

返回说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| user | jsonObject | 否 | 返回当前登录用户序列化以后的 user 实体 |  |
| sessionId | string | 否 | 返回当前登录分配的 sessionId |  |