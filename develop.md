修改中...

# 系统架构设计

# 容错方案
1.架构
分为几个组件：
web-server：web 服务，包括 controller、service等服务
exec-server：主要是包括调度服务
common：公共组件
dao：数据访问层
rpc：web-server 和 exec-server 的接口层
依赖关系如下：

2.调度
2.1方案
2.2容错处理
目前调度系统有2个角色ExecServer和WebServer，WebServer一个实例，ExecServer有一个或多个实例。为解决服务挂掉导致状态丢失的问题。这里做如下容错设计
1、WebServer
WebServer端的状态数据实时更新到数据库，这块不考虑做冗余处理，如果服务挂掉，直接重启服务，然后根据数据库中的信息来构建状态数据
WebServer端会存在如下状态数据：
1) workflow定时调度和依赖数据，此部分数据根据数据库表来恢复
2) workflow运行execId与运行所在execServer数据，此部分数据记录在execution_flows表，根据表中状态为运行态的数据来恢复
WebServer启动后，会将host和端口信息写入数据库。（如果存在记录且host和端口不一致会报错，服务不能启动）
启动时会根据execution_flows表中状态为running的execId和worker信息来重建调度运行信息。
ExecServer管理：
提供服务：注册ExecServer和ExecServer心跳上报。
单独的线程检查心跳超时情况，如果有超时，将该ExecServer的workflow重新提交到其他正常的ExecServer上运行。
2、ExecServer
ExecServer为运行各workflow任务的服务， 各workflow执行的进度情况在数据库中有存储.
ExecServer启动时会到数据库查找WebServer的host和端口，然后向WebServer注册。另有单独的心跳线程定时会向WebServer汇报状态信息，状态信息包括：cpu使用率，内存使用率和在执行execId列表
execServer服务挂掉后，可通过如下方案来恢复：
1) 如果心跳汇报失败，会启动停止服务处理，将在运行workflow全部停止，然后停止ExecServer服务。
 
通信过程如下：

 
针对一些可能出现的情况，我们分析一下：
1.web-server 异常挂掉：挂掉之前，尽可能记录状态。但不保证。
   运行的workflow信息在数据库中有保存，恢复时根据数据库中的信息进行恢复。 
2.web-server 重启：重新接收到 exec-server 的信息，这里关键在于如何处理尚没有调度的服务？比如任务 A，在 9:30 需要调度，但是因为 web-server 重启时间是 9:40，该如何处理？
被错过的调度目前不能恢复。(quartz中有保存当前调度到的时间点，应该是可以恢复，要研究quartz内部的机制)。 
3.exec-server 挂掉：挂掉之前尽量保证任务运行完。但不保证。
挂掉时不会尽量保证任务运行完。这块是通过web-server来保证，将挂掉exec-server上正在运行的workflow调度到其他exec-server运行。 
4.exec-server 重启：重启之后，已经跑过的任务，如果有没有运行完的怎么办？比如，任务 A，运行了一般，有的 node 还没有开始运行，这个时候应该不运行了。
重启后exec-server做为一个新的节点加入， （注意：这里重启时要等待web-server上该exec-server超时后才能加入，否则不让加入）。原来运行的任务会被web-server分配到其他节点，运行时会做判断，运行成功了的node不会再被运行。
5.web-server 获悉 exec-server 心跳失败：这个时候，有两种情况，1是 exec-server 真的挂了，2是 exec-server 可能没有挂。
web-server判断exec-server心跳超时后，会将该exec-server上的任务分配给其他exec-server运行，然后将该exec-server从exec-server列表中清除。 
6.exec-server 获悉自己的心跳失败：这个时候，显然 exec-server 是没有挂的，但是 web-server 可能是认为 exec-server 挂了，有可能 exec-server 接收到心跳了。
exec-server心跳失败后将自身正在运行的任务全部kill掉，然后停止自身的服务。 
 
3.运行分析
对于一个项目资源，我们定义一个变量为：
${localfile.cache}

在上传的时候，需要临时存放一下：
项目资源是放在 ${localfile.cache}/${project-id}/resources/${resource-id}/文件
项目的工作流资源是放在 ${localfile.cache}/${project-id}/workflows/${workflow-id}/文件
如果 push 到了 hdfs，本地立即会进行清空。
 
这里主要探讨如何实际运行一个任务的过程，我们具体的过程如下：
1. 准备环境和目录结构:
通过变量local.exec.base.path来定义本地运行的基本目录，后续用localExecBasePath表示
2. 当运行一个workflow时，首先将相关的资源放到对应每个exec workflow的执行目录下，目录规则为$localExecBasePath/$projectId/$workflowId/$execId
projectId：项目ID workflowId: workflow id execId：workflow exec ID
    2.1）将workflow的zip文件下载到exec workflow目录下，然后解压
    2.2) 解析对应的workflow的定义，分析出需要的项目级资源文件列表，然后将项目级资源文件下载到exec workflow目录下
3. 然后，我们的任务就可以运行了，这里按照类型举例：
    3.1) shell: 可能会用到 jar，以及一些配置文件，这个都是在命令里面直接指定就行了，比如命令可能是 java -classpath a.jar class-name conf/abc.properties, 那么直接用就可以了。
    3.2) mr: 这里任务也是类似的，比如提交一个 mapreduce，为 "bin/hadoop jar hadoop-mapreduce-examples-<ver>.jar wordcount -files dir1/dict.txt#dict1,dir2/dict.txt#dict2 -archives mytar.tgz#tgzdir input output"
    3.3) spark/java: 这里任务也是类似的，不再详述
那么我们如何去描述一个任务是需要一些资源的？以及如何去表达一个 nodes？
比如我描述一个 node 为：
# shell
{
    "script":"ls -l; echo $[yyyy-MM-dd/HH:mm:ss-1/24]; echo $[month_begin(yyyyMMdd,1)]",
    "resources":[{ "res": "ABC.conf", "scope": "project" }]
}
这样我们就知道，ABC.conf是我们需要下载的项目资源了。
如果不是项目级别的资源，不需要放到 resources 这个 key 里面来，因为在代码中直接引用就行了。比如：
# shell
{
  "command": "#!/bin/bash\njava -classpath test.jar com.baifendian.test.QuickSort"
}
因为上传的压缩文件一起解压了，会包含 test.jar，所以是没有问题的。
 
目录结构可能是这样：
localExecBasePath/
   project-id/
     workflow-id/
       exec-id-1/    // 定期清理
         该执行 id 的解压文件，shell 脚本
         使用的项目级资源文件
       exec-id-2/   // 定期清理
         该执行 id 的解压文件，shell 脚本
对于每个执行，首先会将相应的 workflow zip 解压到里面来，并且生成一个 shell 脚本。

# 相关目录说明

* 上传 "工作流/资源" 目录
用途：上传的时候使用，先放在本地，然后上传到 HDFS 中。
1.1资源文件
${local-resource-root-dir}/:projectId/resources/
资源文件放在上面的目录下，一般来说，一个资源 "id/name" 对应了一个资源文件。
资源的命名是用资源名称命名的。
1.2工作流文件
${local-resource-root-dir}/:projectId/workflows/
工作流文件放在上面的目录下，一般来说，一个工作流 "id/name" 对应了一个文件。
工作流的命名是用 工作流名称+".zip" 命名的。

* 下载 "工作流/资源" 目录
用途：上传的资源都会放到 HDFS 上。
1.1资源文件
${hdfs-resource-root-dir}/:projectId/resources/
1.2工作流文件
${hdfs-resource-root-dir}/:projectId/workflows/

* 本地的执行目录
用途：本地执行的工作目录。
${local-exec-root-dir}/:projectId/:workflowId/:execId
 
注意：${local-resource-root-dir} 和 ${exec-root-dir} 一般是不同的。

# 调度依赖规则

首先我们需要明确几个概念：

1.调度周期：调度周期指的是，这次调度到下次调度的时间间隔，调度周期可能是动态变化。

2.调度级别：我们可以把一些调度任务归类为某个级别（分钟，小时，天，周，月），我们认为调度级别是调度周期间隔的最大单位。例如：我们认为一个任务是小时级别，那么他们调度周期间隔的最大单位一定是以小时为单位的，上一个调度级别指得就是前一个小时内这段时间。
 
在实际操作中，我们不能非常准确地判断出一个crontab的调度的级别，但是由于UDP根据一些特征模板生成了调度的crontab，所以通过匹配UDP的特征模板，我们可以间接的获取所有来自UDP的调度crontab的调度级别

那么，分为两种逻辑：

1.我们无法取到调度的级别，crontab不符合UDP的特征。
对于这种情况，其实非常简单，我们只要获取依赖调度上一个调度周期的执行结果即可，如果执行成功那么依赖成功，如果失败依赖失败。

2.我们可以取到调度的级别，crontab符合UDP的特征。
对于这种情况我们需要根据调度的级别做一些特殊处理。

1）任务A依赖任务B，任务A的调度级别比被依赖的任务B的级别大。

对于这种情况我们，其实我们不需要关心B任务上一个调度周期是否完成，我们只需要关心B任务再A任务的调度级别的上一个级别的时间范围内的最后一次调度是否完成或B任务再A任务的当前调度级别直到当前时间的一次调度是否完成就可以了。
举个例子说明这种情况：A任务的调度 0 0 8 * * ？* B任务的调度 0 0 0-23 * * ？ * A任务以来B任务 ，根据UDP特征，A显然是一个天级别任务 B是一个小时级别任务，对于一个天级别的任务，他关心的是上一个天级别里依赖任务是否完成，只需要检测今天0点任务或者昨天23点的任务是否完成，对于今天7点的小时任务是否完成并不关心。所以这种情况我们按照取A任务上一个级别的时间范围内B最后一次调度是否完成即可判断。
 
2）任务A依赖任务B，任务A的调度级别小于或者等于任务B的调度级别。

对于这种情况，调度级别其实已经不再重要，我们只需要关心B任务上一次调度周期是否完成既可以判断依赖结果。
举个例子说明这种情况：A任务的调度 0 0 0-23/6 * * ? * B任务的调度 0 0 0-23/4 * * ？ * ，A任务依赖B任务，根据UDP特征，A显然是一个小时级别的任务，B也是一个小时级别的任务，如果现在是早上6点，我们触发了A任务的调度，那么我们往前推一个调度级别，5点到6点之间 没有B任务触发的周期，那么我们在往前推一个调度级别，直到找到B任务的调度周期为止，在判断B任务的调度周期是否完成以获取依赖结果。此时向前推倒调度级别已经没有意义，只需要直接找到B任务上一次调度周期的结果即可。
对于A任务的调度级别小于B任务是同理的，在上一个调度级别内无法确实是否能找到依赖的任务的调度周期，实际上调度级别只有在处理第一条这种特殊情况下才有作用。
 
以上就是调度系统对于依赖任务是否成功的基本的判断逻辑。

# 导入导出
一.从mysql导入到HDFS

1）配置DataX mysqlRead 到 hdfsWrite 写入到 目标目录

二.从mysql直接导入到hive

1）配置DataX mysqlRead 到 hdfsWrite 写入到 /tmp/sowrdfish/importcache 目录中 命名为:import_mysql_{import_name}_{uuid}

2）在hive default库中建临时表 import_mysql_{import_name}_{uuid}，将步骤1HDFS文件导入临时表中

3）将步骤3中的临时表insert到目标hive表中。

4）关闭hive连接，清理文件。

问题：

1）如何支持map等高级类型。

2）如果导入失败，如何清理失败文件。

三.从文件导入到hive（只支持关系型的结构文件）

1）把文件上传到HDFS 命名为：import_file_{import_name}_{uuid}。保存在 /tmp/sowrdfish/importcache

2）在hive default库中建临时表 import_file_{import_name}_{uuid}，将步骤1HDFS文件导入临时表中

3) 将步骤3中的临时表insert到目标hive表中。

4) 关闭hive连接，清理文件。

四.从hive导出到mysql

1）通过HDFS read 读取 hive 表所在的文件。再通过mysql wirte写入目标表。

问题：

1）如果hive中的分区字段如何保留到结果中。

2）hive中的高级类型(map)写入格式的问题。

3) 是否需要在mysql中生成临时表，减少插入脏数据的风险。

五.从hive导出到mongo 

1）通过HDFS read 读取 hive 表所在的文件。再通过mongoDB wirte写入目标表。

关于支持map等高级类型的解决方案：

1.规定必要格式，提供定制的hive udf 在从临时表插入目标表时进行转换。

2.规定必要格式，修改hdfswriter支持高级类型。