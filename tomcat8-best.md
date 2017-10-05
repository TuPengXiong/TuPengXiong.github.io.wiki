# TOMCAT8 调优
```
<Connector port="8080" protocol="HTTP/1.1"
               maxThreads="1000"
               minProcessors="100"
               maxProcessors="1000"
               minSpareThreads="100"
               maxSpareThreads="1000"
               enableLookups="false"
               URIEncoding="utf-8"
               acceptCount="1000"
               connectionTimeout="20000"
               disableUploadTimeout="ture"
               redirectPort="8443" />
```
## Tomcat并发优化
* minProcessors：最小空闲连接线程数，用于提高系统处理性能，默认值为 10
* maxProcessors：最大连接线程数，即：并发处理的最大请求数，默认值为 75
* acceptCount：允许的最大连接数，应大于等于 maxProcessors ，默认值为 100
* enableLookups：是否反查域名，取值为： true 或 false 。为了提高处理能力，应设置为 false
* connectionTimeout：网络连接超时，单位：毫秒。设置为 0 表示永不超时，这样设置有隐患的。通常可设置为 30000 毫秒。
其中和最大连接数相关的参数为maxProcessors 和 acceptCount 。如果要加大并发连接数，应同时加大这两个参数。
* web server允许的最大连接数还受制于操作系统的内核参数设置，通常 Windows 是 2000 个左右， Linux 是 1000 个左右。 

* maxThreads  客户请求最大线程数
* minSpareThreads    Tomcat初始化时创建的 socket 线程数
* maxSpareThreads   Tomcat连接器的最大空闲 socket 线程数
* enableLookups      若设为true, 则支持域名解析，可把 ip 地址解析为主机名
* redirectPort        在需要基于安全通道的场合，把客户请求转发到基于SSL 的 redirectPort 端口
* acceptAccount       监听端口队列最大数，满了之后客户请求会被拒绝（不能小于maxSpareThreads  ）
* connectionTimeout   连接超时
* minProcessors         服务器创建时的最小处理线程数
* maxProcessors        服务器同时最大处理线程数
* URIEncoding    URL统一编码
## Tomcat内存优化 
1. Tomcat内存优化主要是对tomcat启动参数优化，可以修改catalina.sh中设置JAVA_OPTS参数
```
97行 JAVA_OPTS='-server -Xms1024m -Xmx1024m'
```
* -server  启用jdk 的 server 版；  
* -Xms    java虚拟机初始化时的最小内存；  
* -Xmx   java虚拟机可使用的最大内存； 