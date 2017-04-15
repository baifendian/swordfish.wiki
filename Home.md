swordfish 的目标是提供一个分布式的调度框架，能够支持各种任务类型的调度，用户可以通过 Restful API 与系统进行交互，完成任务的调度工作。

# Restful API 说明
* [[项目管理|project manage]]
* [[用户管理|user manage]]
* [[资源管理|resource manage]]
* [[数据源管理|datasource manage]]
* [[工作流管理|workflow manage]]
* [[调度设置|scheduler]]
* [[运行和运维|workflow exec&maintain]]
* [[数据统计|data statistic]]

# 补充说明
* 在需要写入 `sessionId` 的地方，通过头部来写入：`sessionId: the-session-id`，也可以通过 `Cookie` 来写入：`Cookie: xxx; sessionId=the-session-id`, 优先级为：头部中 `sessionId` > `Cookie` 中 `sessionId`
* API 是具有版本的，客户端访问需要在 `Accept` 中加入版本号，比如：`Accept: xxx; version=1.0`
* 返回日期字段的格式为13位的毫秒时间戳，如：`1490087250094`

# 一些基本字段的定义
| 字段名称 | 定义 | 长度限制(字节) |
| ------------ | ------------- | ------------- |
| 项目名称 | 命名规则为 ^\\w+$, 全局唯一 | [2,64] |
| 用户名称 | 命名规则为 ^\\w+$, 全局唯一 | [6,20] |
| 邮箱名称 | ^([a-z0-9A-Z]+[-|\\.]?)+[a-z0-9A-Z]@([a-z0-9A-Z]+(-[a-z0-9A-Z]+)?\\.)+[a-zA-Z]{2,}$，项目下唯一 | [2,64] |
| 资源名称 | 命名规则为 ^[\\w-\\.]+$, 项目下唯一 | [2,64] |
| 数据源名称 | 命名规则为 ^\\w+$，项目下唯一 | [2,64] |
| 工作流名称 | 命名规则为 ^\\w+$，项目下唯一 | [2,64] |

# 附录
1. [[数据源描述|datasource desc]]
2. [[任务描述|node desc]]
3. [[参数说明|parameter desc]]
4. [[Quartz Cron 语法|quartz cron desc]]