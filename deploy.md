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

# api 服务部署

* 配置
```
cd {swordfish_source_code_home}/

数据库配置：
/home/baseline/swordfish/web-server/target/swordfish-web-server-1.0-SNAPSHOT/conf/dao
```

* 运行

```
cd  {swordfish_source_code_home}/
sh ./web-server/target/swordfish-web-server-{version}/bin/start.sh
```

# 后台调度服务部署
    
* 配置

```
webserver: 
配置 master.properties
execserver:
配置 worker.properties
```

* 运行

```
webserver:
swordfish-daemon.sh start webserver
swordfish-daemon.sh stop webserver

execserver:
swordfish-daemon.sh start execserver
swordfish-daemon.sh stop execserver
```