当前，系统参数主要分为两类：
1.时间相关：比如表示调度程序当前运行的时间，前一天的日期等
2.路径相关：比如资源在 HDFS 上存放的路径等

能用到参数的地方有：
1.DQ：做 DQ 评估的时候，需要知道每天调度的是昨天的数据还是前天的数据，因此需要指定分区，这个分区一般可以包含时间变量。
2.即席查询：即席查询可能会用到时间相关变量。
3.工作流开发：
导入/导出：可能会用到时间，由于 "导入/导出" 都是数仓级别的，一般来说不会涉及到路径相关变量；
mr/spark：一般来说 mr/spark 的操作，可能是输入的文件，输出也是一个文件，而不是表，这可能会用到路径，当然时间变量也是会用到的；
可视化 etl：一般来说，涉及到的是时间；

1.系统参数
根据这些需求，我们设计了 2 类系统参数。
1.1 时间相关的系统参数
注意我们格式化采用的符号为: yyyy-MM-dd HH:mm:ss
${dw.system.bizdate}: 日常调度实例定时的定时时间日期的前一天，格式为 yyyyMMdd，这个变量的翻译分为三种：
直接运行：直接运行的时候，这个变量指的是运行日期的前一天；
定时调度：对于定时任务，比如每天 2:00 运行，或每小时运行一次等，那么如果是 20160818 调度它的，该变量则会解释为 20160817；
补数据：还有一种场景是补数据，我们可能补 2016.08.18 号的数据，那这个变量的值是 20160818，而非 20160817；
${dw.system.bizcurdate}: 日常调度实例定时的定时时间日期，格式为 yyyymmdd，取值为 ${dw.system.bizdate} + 1。
现在我们以一个实例来说明下如何对这两个变量进行翻译。
// 下面 SQL 执行的时间是 2016-10-12 10:51:36
insert into table stat from (select appkey, count(0) from tb1 group by appkey where ds ='${dw.system.bizdate}');
select * from tb1 where ds ='${dw.system.bizcurdate}';
如果我们直接运行上面的语句，那么 ${dw.system.bizdate} 替换为 "20161011",  ${dw.system.bizcurdate} 替换为 "20161012".
如果是调度，比如我们工作流设置为小时调度，每天00:00-23:59时间段里每隔1小时执行一次，那么：
2016-10-12 当天，工作流调度生成 24 个实例：
1）第一个实例定时时间为 2016-10-12 00:00:00，则：
${dw.system.bizdate} 替换的结果为 20161011，
${dw.system.bizcurdate} 替换的结果为 20161012。
2）第二个实例定时时间为 2016-10-12 01:00:00，则：
${dw.system.bizdate} 替换的结果为 20161011，
${dw.system.bizcurdate} 替换的结果为 20161012。
依次类推，它们的时间都是一样的。
如果是补数据，我们实际上会设置补哪天的数据，比如我要补的是 "2016-09-12" ~ "2016-09-20" 的数据，然后补数据频率是 每天15:00 运行，那么我们解析如下：
1）第一个实例补数据为 2016-09-12 15:00:00，则：
${dw.system.bizdate} 替换的结果为 20160912，
${dw.system.bizcurdate} 替换的结果为 20160913。
2）第二个实例定时时间为 2016-09-13 15:00:00，则：
${dw.system.bizdate} 替换的结果为 20160913，
${dw.system.bizcurdate} 替换的结果为 20160914。
3）第三个实例定时时间为 2016-09-14 15:00:00，则：
${dw.system.bizdate} 替换的结果为 20160914，
${dw.system.bizcurdate} 替换的结果为 20160915。
依次类推。
上面的时间也许能满足大部分需求了，但是相对比较粗，只能精确到日期，所以我们又定义了：
${dw.system.cyctime}，格式 yyyyMMddHHmmss，表示的是日常调度实例定时时间（年月日时分秒）。
其中：yyyy表示4位数年份，MM表示2位数月份，dd表示2位数天，HH表示24小时制的时，mm表示2位数分钟，ss表示2位数秒。
我们还是以一个实例来说明如何对其进行解释。
// 下面 SQL 执行的时间是 2016-10-12 10:51:36insert into table stat from (select appkey, count(0) from tb1 group by appkey where ds ='${dw.system.bizdate}');
select * from tb1 where ds ='${dw.system.bizcurdate}';
如果我们直接运行上面的语句，那么 ${dw.system.cyctime} 替换为 "20161012105136".
如果是调度，比如我们工作流设置为小时调度，每天 00:00-23:59 时间段里每隔1小时执行一次，那么：
2016-10-12 当天，工作流调度生成 24 个实例：
1）第一个实例定时时间为 2016-10-12 00:00:00，则：
${dw.system.cyctime}  替换的结果为 20161012000000
2）第二个实例定时时间为 2016-10-12 01:00:00，则：
${dw.system.cyctime}  替换的结果为 20161012010000
如果是补数据，我们实际上会设置补数据的时间，比如我要补的是 "2016-09-12" ~ "2016-09-20" 数据，是每天 15:00 运行，那么我们解析如下：
1）第一个实例定时时间为 2016-09-12 15:00:00，则：
${dw.system.cyctime}  替换的结果为 20160913150000
2）第二个实例定时时间为 2016-09-13 15:00:00，则：
${dw.system.cyctime}  替换的结果为 20160914150000
2）第三个实例定时时间为 2016-09-14 15:00:00，则：
${dw.system.cyctime}  替换的结果为 20160915150000
依次类推。
上面的三个变量，在正常运行和调度的时候，都和具体运行时刻有关，但是在补数据的时候，和具体的运行时刻是没有关系的，因此，我们也定义下面的变量：
${dw.system.runtime}，表示调度时刻的时间，这个变量一般来说比较少用。
1.2 路径相关的系统参数
我们设计了变量为：
${dw.system.files} 变量，这个变量一般用于有读取/写入 HDFS 文件需求的情况，在创建项目的时候，我们会在 HDFS 上创建本项目域的一个空间，这样用户可以通过该变量来得到我们创建的空间，可以在这个空间下写入文件，读取文件等操作，比如我可能想写一个文件 ${dw.system.files}/input/abc.txt。
由于这个空间是项目共享的，可能有些时候，我们希望做到工作流隔离，可以采用变量：${dw.system.flowname} 来做到，当然，用户也可以直接写 workflow 的名称来代替，如 ${dw.system.files}/${dw.system.flowname}/abc.txt 或  ${dw.system.files}/workflow1/abc.txt。
1.3 系统参数总结
类型	变量名称	含义	示例
时间相关	${dw.system.bizdate} 	日常调度实例定时的定时时间前一天，格式为 yyyyMMdd，补数据时，该日期+1	
时间相关	${dw.system.bizcurdate} 	日常调度实例定时的定时时间，格式为 yyyyMMdd，补数据时，该日期+1	
时间相关	${dw.system.cyctime}	日常调度实例定时的定时时间，格式为 yyyyMMddHHmmss，补数据时，该日期+1	
时间相关	${dw.system.runtime}	调度时刻的时间，格式为 yyyyMMddHHmmss，一般很少用到	
路径相关	${dw.system.files}	当前项目的 HDFS 路径	
路径相关	${dw.system.flowname} 	当前 workflow 的名称	

2.自定义参数
支持代码中自定义变量名，声明方式：${变量名}。
那么变量的值怎么设置呢？可以是引用 "系统参数" 或指定 "常量", 当然也可以混合使用。
如，我们可以配置: ${tableName} 为 "table1", 注意具体在前端设置的时候，不需要写 \".
自定义参数的一个强大之处还在于，可以基于系统参数 ${dw.system.cyctime} 来定义，这里实际上定义了一个基准参数。
其实基准参数 ${dw.system.cyctime}=$[yyyyMMddHHmmss], (注意基准参数)
我们定义这种基准变量为 $[...] 格式的，$[yyyyMMddHHmmss] 是可以任意分解组合的，比如：
$[yyyyMMdd]，$[HHmmss]，$[yyyy-MM-dd]，$[HH:mm:ss] 等。注意 $[...] 中的 ... 不允许出现空格。
另外，我们定义获取 "+/-周期" 的方法：
后N年：$[add_months(yyyyMMdd,12*N)]
前N年：$[add_months(yyyyMMdd,-12*N)]
后N月：$[add_months(yyyyMMdd,N)]
前N月：$[add_months(yyyyMMdd,-N)]
后N周：$[yyyyMMdd+7*N]
前N周：$[yyyyMMdd-7*N]
后N天：$[yyyyMMdd+N]
前N天：$[yyyyMMdd-N]
后N小时：$[HHmmss+N/24]
前N小时：$[HHmmss-N/24]
后N分钟：$[HHmmss+N/24/60]
前N分钟：$[HHmmss-N/24/60]
新增需求：
$[month_begin(yyyyMMdd,N)]：月初，N为0表示月初，为其它正数，表示相对于月初的偏移，比如 $[month_begin(yyyyMMdd,1)] 表示当月 2号
$[month_end(yyyyMMdd,-N)]：月末，N为0表示月末，为其它正数，表示相对于月末的偏移，比如 $[month_begin(yyyyMMdd, -1)] 表示当月最后一天往前推一天
$[week_begin(yyyyMMdd,N)]：周一，逻辑同上
$[week_end(yyyyMMdd,-N)]：周日，逻辑同上
$[timestamp(month_begin(yyyyMMdd,N))]：一个长整数, 精确到秒；第一个参数表上面定义的（）
$[timestamp(yyyyMMdd+7*N)]：一个长整数，精确到秒；第一个参数表上面定义的
注意：timestamp 表达式中必须包含 yyyy、MM、dd ，即年、月、日三个元素，否则无法确定日期。如$[timestamp(HHmmss+0)]，这个获取的日期其实1970-01-01，如果希望获取当日的，必须加上年月日，如$[timestamp(yyyyMMddHHmmss+0)]
例如，自定义参数配置如下：
thishour=$[yyyy-MM-dd/HH:mm:ss]
lasthour =$[yyyy-MM-dd/HH:mm:ss-1/24]
2016年10月12日当天，工作流生成 24 个实例：
1）第一个实例定时时间为 2016-10-12 00:00:00，那么thishour 替换的结果为 2016-10-12/00:00:00，lasthour 替换的结果为 2016-10-11/23:00:00。
2）第二个实例定时时间为 2016-10-12 01:00:00，那么thishour 替换的结果为 2016-10-12/01:00:00，lasthour 替换的结果为 2016-10-12/00:00:00。
3）以此类推第 24 个实例定时时间为 2016-10-12 23:00:00，那么 thishour 替换的结果为 2016-10-12/23:00:00，lasthour 替换的结果为 2016-10-12/22:00:00。 