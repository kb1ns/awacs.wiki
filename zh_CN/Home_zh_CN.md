## Welcome to AWACS

[wiki, coming soon]()

## 功能特点

- 实时的监控与报警
- 无代码侵入
- 基于插件的架构
- 非常小的性能影响
- 支持自定义插件和上报数据存储

## 架构概述

![](static/structure.jpg)

* server: AWACS的服务端, 提供agent启动时的配置和插件下载以及接收应用在运行期上报的数据;
* plugin: 监控插件, 独立打包成jar;
* repository: 服务端需要使用的外部资源, 如MongoDB, MySQL等;
* JVM: 被监控的目标;
* agent: 被监控目标上运行的agent;

## 文档索引

- [开始](Begin_zh_CN)
    * [一个简单的例子](Begin_zh_CN#一个简单的例子)
    * [在容器中使用](Begin_zh_CN#在容器中使用)
    * [配置](Begin_zh_CN#配置)
    * [插件](Begin_zh_CN#插件)
    * 使用stacktrace插件
    * 使用mxbean插件
    * AWACS集群

- 扩展AWACS
    * 一个简单的例子
    * 自定义存储
    * 自定义传输协议
