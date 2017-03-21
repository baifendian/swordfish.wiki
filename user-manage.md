# 1.新增用户

>说明："系统管理员" 才有权限增加用户。代理用户列表支持 "*"，来匹配所有用户。

    POST  /users/:name
    Parameters: email={email}&desc={desc}&password={password}&phone={phone}&proxyUsers={proxyUsers}
 
    Response:
    Status: 201 Created
    {
      "name": "bdi_user",
      "email": "bdi_user@baifendian.com",
      "desc": "bdi 用户",
      "password": "xxxxxx",
      "phone": "22222222",
      "proxyUsers": ["hadoop","bdi"],
      "createTime": 1468391778000,
      "modifyTime": 1468391778000
    }

请求说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| email | string | 是 | 用户邮箱 | 邮箱会进行校验, 长度限制为 [2,64] |
| desc | string | 否 | 用户描述 | 描述信息，长度限制为 [2,64] |
| password | string | 是 | 登陆密码, 长度限制为 [2,20] | |
| phone | string | 否 | 用户电话号码，长度限制为 [0,18] | |
| proxyUsers | jsonArray | 是 | 代理执行用户列表，支持 * 用于全匹配, 有 * 的时候，不应该出现其它用户 | |
	
# 2.修改用户

>说明："系统管理员和用户自己" 有权限修改用户信息，另外用户自己无权限修改 proxyUsers 信息, 注意修改是部分修改，传什么修改什么。

    PATCH	 /users/:name
    Parameters: email={email}&desc={desc}&password={password}&phone={phone}

    Response:
    Status: 200 OK

请求说明：所有参数都是可选的。

返回同上。

# 3.删除用户

>说明："系统管理员" 才有权限删除用户信息，必须保证 "项目/资源/数据源/工作流" 不为空才能删除。

    DELETE /users/:name

    Response:
    Status: 204 No Content

# 4.查询用户

>说明："系统管理员" 有权限查询所有用户信息，用户可以查看自己的用户信息。

    GET  /users
    Parameters: allUser=true

    Response:
    Status: 200 OK
    [
      {
        "name": "bdi_user",
        "email": "bdi_user@baifendian.com",
        "password": "xxxxxx",
        "phone": "13876544222",
        "proxyUsers": ["hadoop","bdi"],
        "createTime": 1468391778000, 
        "modifyTime": 1468391778000
      }
    ]

请求说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| allUser | bool | 否 | 是否查询所有用户 | 默认为 false，只有当是管理员的时候，传 true 有效 |

# 5.用户认证

>说明：登陆才能认证。

    POST  /login
    Parameters: name={name}&email={email}&password={password}

    Response:
    Status: 201 Created
    {
      "user": {
        "name": "bdi_user",
        "desc": "bdi 用户",
        "email": "bdi_user@baifendian.com",
        "phone": "22222222",
        "proxyUsers": ["hadoop","bdi"],
        "createTime": 1468391778000,
        "modifyTime": 1468391778000
      },
      "sessionId": "the session id"
    }

请求说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| name | string | 否 | 用户名称 | 用户名和邮箱必须至少出现一个 |
| email | string | 否 | 用户邮箱| 用户名和邮箱必须至少出现一个 |
| password | string | 是 | 登录密码 |  |

返回说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| user | jsonObject | 否 | 返回当前登录用户序列化以后的 user 实体 |  |
| sessionId | string | 否 | 返回当前登录分配的 sessionId |  |

# 6.代理用户密码修改

>说明：用户可以修改自己管理的代理账号的密码信息，在 hive 等需要账号访问的地方会使用到。

    POST/PUT  /users/:name/proxyUsers/:proxyUser
    Parameters: password={password}
 
    Response:
    Status: 200 OK