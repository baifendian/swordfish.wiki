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