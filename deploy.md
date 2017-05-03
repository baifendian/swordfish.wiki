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

mysql> CREATE DATABASE {db-name} DEFAULT CHARACTER SET utf8 DEFAULT COLLATE utf8_general_ci;
mysql> GRANT ALL PRIVILEGES ON {db-name}.* TO '{db-user}'@'%' IDENTIFIED BY '{password}';
mysql> GRANT ALL PRIVILEGES ON {db-name}.* TO '{db-user}'@'localhost' IDENTIFIED BY '{password}';
mysql> flush privileges;
```

* 创建表

> 说明：sql 为 `{swordfish_source_code_home}/sql/create-table.sql`

```
mysql -h {hostname} -u {db-user} -p{password} -D {db-name} < {swordfish_source_code_home}/sql/create-table.sql
```
> 创建quartz相关表，sql为 `{swordfish_source_code_home/sql/CreateQuartTables.sql`
```
mysql -h {hostname} -u {db-user} -p{password} -D {db-name} < {swordfish_source_code_home}/sql/CreateQuartTables.sql
```

# 服务配置-方案一

> 说明：配置文件位于 {swordfish_source_code_home}/target/swordfish-all-{version}/swordfish-{module}-1.0-SNAPSHOT/conf 下面。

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

# 执行任务的环境变量文件，由于各工作流的执行用户是不一样的，这里配置全局的环境变量信息，如 
# HADOOP_HOME，PATH 等。另注意该文件存放路径需保证各执行用户有访问权限
sf.env.file=~/.sf_env.sh
```
具体 sf.env.file 文件的示例(该文件需要具备 0777 权限)：

```
export HADOOP_HOME=/home/bfd_hz/hadoop
export HADOOP_CONF_DIR=/home/bfd_hz/hadoop/etc/hadoop/

export SPARK_HOME=/home/bfd_hz/spark

export JAVA_HOME=/opt/java
export SCALA_HOME=/opt/scala

export HIVE_HOME=/home/bfd_hz/hive

export HBASE_HOME=/home/bfd_hz/hbase

export PATH=$HIVE_HOME/bin:$HADOOP_HOME/bin:$SPARK_HOME/bin:$JAVA_HOME/bin:$SCALA_HOME/bin:$HBASE_HOME/bin:$PATH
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

dao/data_source.properties 配置说明（注意下面的配置需要和上面数据库初始化中的 {db-name}, {db-user}, {password} 保存一致）：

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

master.properties 重要配置说明：

```
# master 请求 worker 第一次失败后的，默认的重试次数（0 表示不重试）
masterToWorker.failRetry.count=2

# master 请求 worker 的 executionFlow 队列大小的最大值
masterToWorker.executionFlow.queueSize=10000

# master 心跳检查间隔, 配置的要小于等于 master.heartbeat.timeout.interval
master.heartbeat.check.interval=10

# master 心跳超时间隔, 注意要配置的比executor.heartbeat.interval 稍长点
master.heartbeat.timeout.interval=10

# master 启动端口
master.port=10000
```

quartz.properties 重要配置说明：

```
# quartz jdbc连接url
org.quartz.dataSource.myDS.URL=

# quartz jdbc 用户
org.quartz.dataSource.myDS.user=

# quartz jdbc 连接密码
org.quartz.dataSource.myDS.password=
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

common/hive/hive.properties 重要配置说明：

```
# hive metastore 地址，使用metastore server时配置
hive.metastore.uris=

# hive thrift 地址 
hive.thrift.uris=
```

job/hive.properties 重要配置说明：

```
# 有自定义udf函数时，jar 包存放的 hdfs 根路径，下面再按 jobId 分目录
job.hive.udfjar.hdfs.basepath=
```

worker.properties 重要配置说明（配置 executor 节点相关配置信息）：
```
# executor 端口
executor.port=7777

# executor心跳汇报间隔
executor.heartbeat.interval=10

# adhoc运行线程池大小
executor.adhocrunner.threads=20

# flow运行线程池大小
executor.flowrunner.threads=20

# node运行线程池大小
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

由于 exec-server 通过 sudo 方式来实现作业由指定用户执行，这里启动 exec-server 服务的用户需要开通 sudo 权限，另为避免以下错误 "sudo: sorry, you must have a tty to run sudo" 需做如下修改：
```
vi /etc/sudoers (最好用 visudo 命令)

注释掉 Default requiretty 一行

#Default requiretty
```

# 服务配置-方案二

采用 install.sh 脚本，修改其中的变量信息，替换为正确的值。然后运行 install.sh:

```
# 其中 -r true 表示会执行配置文件的变量替换，-r false 表示不会执行替换
./install.sh -r <true|false>
```

另外，关于 sf.env.file 文件参见上面说明。

# 启停
* 1.启停 API

```
cd {swordfish_source_code_home}/target/swordfish-all-{version}/swordfish-web-server-{version}
./bin/swordfish-daemon.sh start web-server
./bin/swordfish-daemon.sh stop web-server
```

* 2.启停 Master

```
cd {swordfish_source_code_home}/target/swordfish-all-{version}/swordfish-master-server-{version}
./bin/swordfish-daemon.sh start master-server
./bin/swordfish-daemon.sh stop master-server
```

* 3.启停 Worker

```
cd {swordfish_source_code_home}/target/swordfish-all-{version}/swordfish-exec-server-{version}
./bin/swordfish-daemon.sh start exec-server
./bin/swordfish-daemon.sh stop exec-server
```

上面操作，注意启动之后查看进程是否存在，停止之后进程是否关闭。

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

# FAQ

* 服务启动失败

可能是端口重复导致，请检测一下端口是否被占用。

* master-server 启动失败

检查一下数据库中的表 `master_server`，看是否具有记录，如果记录中的 ip:port 和当前启动的 `master_server` 不一致，则需要删除数据库中的记录，或者修改为一致的。
