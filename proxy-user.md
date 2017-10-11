# 1.查询禁用的代理用户列表
> 说明：代理用户指的是执行任务的时候，以哪个用户来执行，系统中配置了一系列的禁用用户，比如 `root` 一般是不能作为代理用户的。

    GET  /prohibitProxyUsers

    Response:
    Status: 200 OK
    {
      "prohibitProxyUsers": ["root","swordfish"]
    }

# 2.判断用户是否是禁用的代理用户

> 说明：用户可以查看某个用户是否是禁用的代理用户。

    GET  /prohibitProxyUsers/isProhibit
    Parameters: proxyUser={proxyUser}

    Response:
    Status: 200 OK
    {
      "type": 0
    }

请求说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| proxyUser | string | 是 | 待查询的用户名称 | |

返回说明：

| 参数 | 类型 | 是否必选 | 描述 | 说明 |
| ------------ | :-------------: | :-------------: | :-------------: | ------------- |
| type | int | 是 | 如果是禁用用户，则返回 1，否则返回 0 | |