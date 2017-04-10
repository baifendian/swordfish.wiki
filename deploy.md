# 编译

```
git clone https://github.com/baifendian/swordfish.git
    
cd  {swordfish_source_code_home}
mvn -U clean package assembly:assembly -Dmaven.test.skip=true
```

正常编译完后，会在当前目录生成 `target/swordfish-all-{version}`.

查看该目录, 如下：

```
swordfish-exec-server-{version}
swordfish-web-server-{version}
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

# 服务部署

1. 配置

```
cd {swordfish_source_code_home}/target/swordfish-all-{version}-SNAPSHOT/swordfish-{module}-{version}-SNAPSHOT/conf
.
├── application.properties     //web-server 主配置文件,包含端口号、链接超时等。
├── common
│   ├── base_config.properties    //common 基础配置，包含停用用户名、文件缓存路径、文件下载缓存路径、hdfs文件缓存路径、执行文件缓存路径等。
│   ├── hadoop
│   │   └── hadoop.properties   //hadoop环境配置文件。
│   ├── mail.properties      //邮件服务器配置文件。
│   └── search.properties    //ES搜索引擎配置文件。
├── dao
│   └── data_source.properties   //数据源配置文件，包含mysql数据库与连接池的配置。
├── logback.xml          //日志配置文件。
├── master.properties     //master-server 主配置文件。
└── quartz.properties     //定时调度配置文件。
```

2. 启停 API

```
swordfish-daemon.sh start web-server
swordfish-daemon.sh stop web-server
```

3. 启停 Master

```
swordfish-daemon.sh start master-server
swordfish-daemon.sh stop master-server
```

4. 启停 Worker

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
    - {swordfish_source_code_home}/target/swordfish-all-{version}-SNAPSHOT/swordfish-exec-server-{version}/logs/exec-server*.log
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