# 编译

    git clone https://github.com/baifendian/swordfish.git
    
    cd  {swordfish_source_code_home}
    mvn -U clean package assembly:assembly -Dmaven.test.skip=true

# 数据库初始化

* 创建 db
	进入数据库执行
```sql
CREATE DATABASE swordfish
```
* 建表
    进入数据库执行
```sql
USE swordfish
```
     执行源码目录下的sql目录内脚本中的sql

# api 服务部署

    // 下面描述运行方式
    cd  {swordfish_source_code_home}/
	sh ./web-server/target/swordfish-web-server-1.0-SNAPSHOT/bin/start.sh

# 后台调度服务部署
    
    // 下面描述运行方式
