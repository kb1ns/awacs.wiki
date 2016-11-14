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
