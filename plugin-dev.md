修改中...

插件开发需实现com.baifendian.swordfish.common.job.Job接口

## Job接口
Job接口通过以下方法来实现对应的作业逻辑。 
   
    // 作业前处理
    void before() throws Exception;
    // 作业处理
    void process() throws Exception;
    // 作业后处理
    void after() throws Exception;

作业实例化时通过带以下参数的构造方法来实例化处理：

    protected AbstractJob(String jobIdLog, JobProps props, Logger logger) 
    jobIdLog  生成的作业idLog
    props  作业配置信息,各类作业根据此配置信息生成具体的作业
    logger 日志实例

如果插件需要使用到项目级别的资源信息，需要实现如下接口方法

    BaseParam getParam();

为支持取消作业处理，需实现如下接口方法

    void cancel() throws Exception;
    boolean isCanceled();


## JobProps类
JobProps类保存了作业的上下文信息以及作业的配置参数信息，如项目Id、workflowId、nodeId、作业执行用户、作业配置参数(JSON字符串)，作业执行目录、自定义参数等信息。

## BaseParam类
BaseParam抽象类有2个方法

    // 获取插件需要的项目级资源文件清单，用于调度系统获取对应的资源文件到执行目录
    public abstract List<String> getResourceFiles(); 
    // 校验参数的合法性。目前没用到
    public boolean checkValid()

## AbstractProcessJob类
为了简化插件的开发，提供了AbstractProcessJob抽象类，用于简化命令行类插件的开发，不用实现process()方法，实现
abstract ProcessBuilder createProcessBuilder() 返回一个ProcessBuilder类即可，AbstractProcessJob封装了环境变量处理、代理用户切换执行等逻辑。
具体插件开发时可以参考现有的插件

## 插件部署
将插件的jar包放入exec-server的lib目录下，然后修改conf目录下的配置文件plugin_jobs.xml,参考示例如下：

    <pluginJobs>
        <pluginJob>
            <name>FILE_IMPORT_SQL</name>
            <className>com.baifendian.swordfish.execserver.job.upload.UploadJob</className>
            <isLongJob>false</isLongJob>
        </pluginJob>
    </pluginJobs>
