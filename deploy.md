# 编译

```
git clone https://github.com/baifendian/swordfish.git
    
cd  {swordfish_source_code_home}
mvn -U clean package assembly:assembly -Dmaven.test.skip=true
```

正常编译完后，会在当前目录生成 `target/swordfish-all-{version}`.

查看该目录, 如下：

```
.
├── swordfish-exec-server-{version}
├── swordfish-master-server-{version}
└── swordfish-web-server-{version}
```

# 数据库初始化

* 创建 db 和 账号

```
mysql -h {hostname} -u {admin-user} -p{password}

mysql> CREATE DATABASE {db-name};
mysql> GRANT ALL PRIVILEGES ON {db-name}.* TO '{db-user}'@'%' IDENTIFIED BY '{password}';
mysql> GRANT ALL PRIVILEGES ON {db-name}.* TO '{db-user}'@'localhost' IDENTIFIED BY '{password}';
mysql> flush privileges;
```

* 创建表

> 说明：sql 为 `{swordfish_source_code_home}/sql/create-table.sql`

```
mysql -h {hostname} -u {db-user} -p{password} -D {db-name} < {swordfish_source_code_home}/sql/create-table.sql
```

# 服务配置

* 1.配置 common

```
.
├── base_config.properties
├── hadoop
│   └── hadoop.properties
├── mail.properties
└── search.properties
```

base_config.properties 中的重要配置：

```
# 表示禁用用户列表，即任务不能以这些账号进行执行，一般列出具备 root 权限的用户
prohibit.user.list=

# 执行任务的环境变量文件
sf.env.file=
```

hadoop/hadoop.properties 配置说明：需要将相关的 hadoop 访问地址改为正确的地址。

mail.properties 配置说明：邮件配置，修改相应的配置即可。

search.properties 配置说明：

```
# es 连接地址，注意这里是 es 的 node 连接地址，一般端口为 9300
es.address =

# es 集群的名称
es.cluster.name =
```

* 2.配置 dao

```
.
└── dao
    └── data_source.properties
```

dao/data_source.properties 配置说明：

```
# mysql 的连接信息，需要修改的
spring.datasource.url=

# mysql 连接账号
spring.datasource.username=

# mysql 连接密码
spring.datasource.password=
```

* 3.配置 web-server

```
.
├── application.properties
└── logback.xml
```

application.properties 配置说明：

```
# api 应用启动的端口，默认为 12345
server.port=
```

* 4.配置 master-server
```
.
├── master.properties
├── quartz.properties
└── logback.xml
```

master.properties 配置说明：master相关配置。
```
# master 请求 worker 第一次失败后的，重试次数（0表示不重试）
masterToWorker.failRetry.count=2

# master 请求 worker 的executionFlow队列大小的最大值
masterToWorker.executionFlow.queueSize=10000
# master 心跳检查间隔,配置的要小于等于master.heartbeat.timeout.interval
master.heartbeat.check.interval=10
# master 心跳超时间隔, 注意要配置的比executor.heartbeat.interval 稍长点
master.heartbeat.timeout.interval=10
# master 启动端口
master.port=10000
```

quartz.properties 配置说明：定时调度相关配置
```
# threadPool
org.quartz.scheduler.instanceName=QuartzScheduler
org.quartz.threadPool.threadCount=10
org.quartz.threadPool.class=org.quartz.simpl.SimpleThreadPool

# jobStore
org.quartz.jobStore.class=org.quartz.impl.jdbcjobstore.JobStoreTX
org.quartz.jobStore.driverDelegateClass=org.quartz.impl.jdbcjobstore.StdJDBCDelegate
org.quartz.jobStore.tablePrefix=QRTZ_
org.quartz.jobStore.dataSource=myDS

# datasoure
org.quartz.dataSource.myDS.driver=com.mysql.jdbc.Driver

## [!!部署的时候, 这个是要替换的!!]
org.quartz.dataSource.myDS.URL=jdbc:mysql://172.18.1.22:3306/swordfish?autoReconnect=true

##  [!!部署的时候, 这个是要替换的!!], 开发环境是 admin, 测试环境是 root
org.quartz.dataSource.myDS.user=swordfish

##  [!!部署的时候, 这个是要替换的!!], 开发环境是 admin@daydayup, 测试环境是 root
org.quartz.dataSource.myDS.password=myswordfish
org.quartz.dataSource.myDS.maxConnections=5
org.quartz.dataSource.myDS.validationQuery=select 1
org.quartz.dataSource.myDS.idleConnectionValidationSeconds=50
org.quartz.dataSource.myDS.validateOnCheckout=true
org.quartz.jobStore.txIsolationLevelSerializable=false
```

* 5.配置 exec-server
```
├── common.hive
│   └── hive.properties
├── hive
│   └── hive.properties
├── worker.properties
├── plugin_jobs.xml
└── logback.xml
```

common/hive/hive.properties 配置说明，配置hive连接池相关信息：
```
# hive metastore 地址 [!!部署的时候, 这个是要替换的!!]
hive.metastore.uris=thrift://172.18.1.22:9083
# hive thrift 地址 [!!部署的时候, 这个是要替换的!!]
hive.thrift.uris=jdbc:hive2://localhost:10000/%s
# hive uri [!!部署的时候, 这个是要替换的!!]
hive.uris=jdbc:hive2://localhost:10000
hive.driverClass=org.apache.hive.jdbc.HiveDriver
# hive user [!!部署的时候, 这个是要替换的!!], 开发环境是 bfd_hz, 测试环境是 hadoop
hive.root.user=user
# hive password [!!部署的时候, 这个是要替换的!!], 开发环境是 12345, 测试环境是 12345
hive.root.password=password
# [!!部署的时候, 这个是要替换的!!]
javax.jdo.option.ConnectionURL=jdbc:mysql://localhost:3306/hive
# [!!部署的时候, 这个是要替换的!!], 开发环境是 admin, 测试环境是 root
javax.jdo.option.ConnectionUserName=user
# [!!部署的时候, 这个是要替换的!!], 开发环境是 admin@daydayup, 测试环境是 root
javax.jdo.option.ConnectionPassword=password
# driver class name
javax.jdo.option.ConnectionDriverName=com.mysql.jdbc.Driver
#超时时间，单位为ms，默认为3s
hivemeta.pool.timeout=3000
#最大活跃连接数
hivemeta.pool.maxActive=1024
#链接池中最大空闲的连接数,默认为100
hivemeta.pool.maxIdle=100
#连接池中最少空闲的连接数,默认为0
hivemeta.pool.minIdle=0
#当连接池资源耗尽时，调用者最大阻塞的时间
hivemeta.pool.maxWait=2000
#空闲链接”检测线程，检测的周期，毫秒数，默认位3min，-1表示关闭空闲检测
hivemeta.pool.timeBetweenEvictionRunsMillis=180000
#空闲时是否进行连接有效性验证，如果验证失败则移除，默认为false
hivemeta.pool.testWhileIdle=false
#database 的组织规则
hive.db.name=#orgName_#projectName
#database 的用户规则
hive.user.name=#orgName_#projectName
```

job/hive.properties 配置说明，配置hive类作业附属配置信息：
```
#有自定义udf函数时，jar包存放的hdfs根路径，下面再按jobId分目录
job.hive.udfjar.hdfs.basepath=/tmp/swordfish/hiveJars
```

worker.properties 配置说明，配置executor节点相关配置信息
```
# executor 端口
executor.port=7777
# executor心跳汇报间隔
executor.heartbeat.interval=10
## adhoc运行线程池大小
executor.adhocrunner.threads=20
## flow运行线程池大小
executor.flowrunner.threads=20
## node运行线程池大小
executor.noderunner.threads=100
```

plugin_jobs.xml 配置说明，作业插件配置信息，包括作业类型名及对应的class类名：
```
<pluginJobs>
    <pluginJob>
        <name>UPLOAD</name>
        <className>com.baifendian.swordfish.execserver.job.upload.UploadJob</className>
        <isLongJob>false</isLongJob>
    </pluginJob>
</pluginJobs>
```


# 启停
* 1.启停 API

```
swordfish-daemon.sh start web-server
swordfish-daemon.sh stop web-server
```

* 2.启停 Master

```
swordfish-daemon.sh start master-server
swordfish-daemon.sh stop master-server
```

* 3.启停 Worker

```
swordfish-daemon.sh start exec-server
swordfish-daemon.sh stop exec-server
```

# 日志收集

日志收集，采用的是 ELK 框架，即 elasticsearch，logstash，kibana，另外还有 filebeat 组件。其中 filebeat 用于扫描日志文件，将日志发送到 logstash 服务，logstash 服务则完成将日志切分，发送到 elasticsearch 服务。 

* filebeat(日志 -> logstash)

```
# 配置文件如下(swordfish-filebeat.yml)：

filebeat.prospectors:
- input_type: log
  multiline.timeout: 1s
  paths:
    - {swordfish_source_code_home}/target/swordfish-all-{version}/swordfish-exec-server-{version}/logs/exec-server*.log
  multiline:
    pattern: '^\['
    negate: true
    match: after
#  exclude_lines: ["^\\[DEBUG\\]"]

output.logstash:
  hosts: ["{logstash-ip}:{logstash-port}"]
```

启动方式为：

```
./filebeat -e -c swordfish-filebeat.yml -d publish &
```

* logstash(logstash -> elasticsearch)

```
# 配置文件如下(swordfish-pipeline.conf)：

input {
  beats {
    port => "{logstash-port}"
  }
}
# The filter part of this file is commented out to indicate that it is
# optional.
# filter {
#
# }
#

filter {
  grok {
    match => { "message" => ["%{LOGLEVEL:logLevel}\]\[%{NUMBER:nanoTime:integer}\](?<V1>.*)\[jobId=(?<jobId>[\w\d\-_]+)\](?<V2>.*)", "%{LOGLEVEL:logLevel}\]\[%{NUMBER:nanoTime:integer}\](?<V1>.)(?<V2>.*)"] }
    add_field => { "nest_msg" => "[%{logLevel}]%{V1}%{V2}" }
    remove_field => [ "message", "V1", "V2" ]
  }

  if ![jobId] {
  drop {}
}

mutate {
  convert => { "nanoTime" => "integer" }
}
}

output {
  stdout {
    codec => json
  }
  elasticsearch {
    hosts => [ "{es-ip}:{es-port}", "{es-ip}:{es-port}", "{es-ip}:{es-port}" ]
    codec => json
    index => "swordfish-logstash-%{+YYYY.MM.dd}"
  }
}
```

启动方式为：

```
bin/logstash -f swordfish-pipeline.conf &
```