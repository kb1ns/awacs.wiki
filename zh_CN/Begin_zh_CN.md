## 一个简单的例子

1. 编译

    ```
    cd awacs && mvn clean package
    cd awacs-server/target && unzip awacs-server.zip
    ```

2. AWACS的官方插件默认使用MongoDB作为上报数据存储源, 所以需要一个MongoDB服务

3. 编辑awacs-server/conf/awacs.properties修改MongoDB的地址

4. 启动AWACS服务端

    ```
    sh awacs-server/bin/start.sh
    ```

5. AWACS提供了一个jar包形式的spring webapp作为demo, 当然任何spring mvc应用只需添加JVM参数即可加载agent

    ```
    java -javaagent:/path/to/awacs/awacs-agent/target/awacs-agent.jar=http://127.0.0.1:7200 -jar /path/to/awacs/awacs-demo/target/awacs-demo-0.1.4.jar
    ```

    ![](static/webapp.png)


6. 请求我们的demo程序, 即可在MongoDB中看见agent上报的监控数据(由stacktrace插件监控的方法栈调用时间)

    ```
    curl 127.0.0.1:8080/v1/test1?name=test
    curl 127.0.0.1:8080/v1/test2/hello
    ```
    
![](static/mongodemo.png)

## 在容器中使用

以tomcat为例, 在$CATALINA_HOME/bin/catalina.sh中找到$JAVA_OPTS环境变量, 在下一行添加:

```
    JAVA_OPTS="$JAVA_OPTS -javaagent:/env/src/awacs-agent.jar=http://127.0.0.1:7200"
```

然后启动重启tomcat即可(注意=后面的是awacs服务端的地址, http前缀不能省略)

## 配置

AWACS的配置99%集中在服务端, 另外1%的配置就是被监控的程序前加上的agent参数的AWACS服务地址, 如上面的http://127.0.0.1:7200 
AWACS服务端需要包含三部分配置: 网络配置, 插件配置, 外部资源配置.    
网络配置包含绑定的IP地址, 端口号以及处理请求的线程池核心数. 默认情况下AWACS监听7100和7200两个端口, 分别用于上报数据的通信和插件下载服务. 除绑定IP地址外其余使用默认即可.    
插件配置定义了AWACS使用哪些插件, 除了每个插件必须有的pluginClass,handlerClass,keyClass,keyValue之外, 每个插件可以自定义运行所需读取的参数.插件一节会详细叙述.    
外部资源是AWACS处理上报资源所需使用的一些类, 典型的如MailRepository用于插件发送邮件报警, MongoRepository用于存储上报信息, 每个repository也可以拥有自定义的配置. 另外AWACS本身不包含任何Repository的实现, 每个repository以独立jar的形式放置在lib目录中.

AWACS配置例子:

```
awacs.servers = 1

awacs.servers.1.tcp_bind_host = 127.0.0.1
awacs.servers.1.tcp_bind_port = 7100
awacs.servers.1.tcp_boss_core = 1
awacs.servers.1.tcp_worker_core = 8
awacs.servers.1.http_bind_host = 127.0.0.1
awacs.servers.1.http_bind_port = 7200
awacs.servers.1.http_boss_core = 1
awacs.servers.1.http_worker_core = 8


awacs.plugins = stacktrace,mxbean

awacs.plugins.stacktrace.pluginClass = io.awacs.plugin.stacktrace.StackTracePlugin
awacs.plugins.stacktrace.handlerClass = io.awacs.plugin.stacktrace.StackTraceHandler
awacs.plugins.stacktrace.keyClass = io.awacs.protocol.binary.ByteKey
awacs.plugins.stacktrace.keyValue = 1
awacs.plugins.stacktrace.pluginProperties.packagePrefix = io.awacs.demo
awacs.plugins.stacktrace.handlerProperties.notification.enable = false
awacs.plugins.stacktrace.handlerProperties.notification.excludeExceptionPrefix = io.awacs.demo
awacs.plugins.stacktrace.handlerProperties.notification.recipients.to = to1@example.com,to2@example.com
awacs.plugins.stacktrace.handlerProperties.notification.recipients.cc = cc1@example.com,cc2@example.com


awacs.plugins.mxbean.pluginClass = io.awacs.plugin.mxbean.MXBeanPlugin
awacs.plugins.mxbean.handlerClass = io.awacs.plugin.mxbean.MXBeanHandler
awacs.plugins.mxbean.keyClass = io.awacs.protocol.binary.ByteKey
awacs.plugins.mxbean.keyValue = 2


awacs.repositories = mongo,email

awacs.repositories.mongo.class = io.awacs.repository.MongoRepository
awacs.repositories.mongo.addresses = 127.0.0.1:27017
awacs.repositories.mongo.db = awacs

awacs.repositories.email.class = io.awacs.repository.EmailRepository
awacs.repositories.email.username = user@host
awacs.repositories.email.password = password
awacs.repositories.email.mail.host = mail.example.com
awacs.repositories.email.mail.transport.protocol = smtp
awacs.repositories.email.mail.smtp.port = 25
```

## 插件
    
AWACS框架本身不含有监控逻辑, 全部交由具体的插件执行, 类似于maven.    
插件以jar包的形式存在, 文件名必须是awacs-xx-plugin.jar的形式, 否则不能被正确加载.    
插件放置在AWACS服务端的plugins目录中, 当AWACS启动时会根据conf/awacs.properties中的插件配置初始化.     
每个插件可以有自己独有的配置项, Handler所需的参数定义在awacs.plugins.pluginName.pluginProperties.之后; Plugin所需的参数定义在awacs.plugins.stacktrace.handlerProperties.之后. AWACS会读取配置并且将每个插件自定义的配置传入.      
每个agent启动的时候会下载服务端配置的插件jar到本地, 所以插件的jar即会被服务端引用, 又会被agent端引用.    
一个插件至少需要两个类, 一个需要实现io.awacs.core.Plugin接口, 由agent端调用, 典型的使用如字节码修改.
  
 
```

    public interface Plugin {

        PluginDescriptor getDescriptor();

        void setDescriptor(PluginDescriptor descriptor);

        Instrumentation getInstrumentation();

        void setInstrumentation(Instrumentation inst);

        void boot();

    }

```

另一个需要实现io.awacs.core.PluginHandler接口, 由服务端调用, 定义如何处理对应Plugin实现类发来的消息.


```
    public interface PluginHandler extends Configurable {

        Message handle(Message message, InetSocketAddress address);

    }
```

每个插件需要在配置文件中用一个Key来表示, AWACS当前默认使用私有的二进制协议, key可以是0-255的任意数字, 占一个字节.


