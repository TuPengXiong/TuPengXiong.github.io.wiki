# Zookeeper 服务器安装

## 下载 安装包 

 官网 http://zookeeper.apache.org/ 这里以 zookeeper-3.4.9.tar.gz 为例

1 解压 文件

```
sudo tar -zvxf zookeeper-3.4.9.tar.gz
```
2 复制配置文件 

```
sudo cp zookeeper-3.4.9/conf/zoo_sample.cfg zookeeper-3.4.9/conf/zoo.cfg
```
3 启动服务

```
sudo ./zookeeper-3.4.9/bin/zkServer.sh start

ZooKeeper JMX enabled by default
Using config: /usr/local/zookeeper-3.4.9/bin/../conf/zoo.cfg
Mode: standalone
```

4 连接到服务器
```
sudo ./bin/zkCli.sh -server 127.0.0.1:2181

你可以看到：
Connecting to 127.0.0.1:2181
2017-02-15 09:57:15,734 [myid:] - INFO  [main:Environment@100] - Client environment:zookeeper.version=3.4.9-1757313, built on 08/23/2016 06:50 GMT
2017-02-15 09:57:15,737 [myid:] - INFO  [main:Environment@100] - Client environment:host.name=localhost
2017-02-15 09:57:15,737 [myid:] - INFO  [main:Environment@100] - Client environment:java.version=1.7.0_111
2017-02-15 09:57:15,740 [myid:] - INFO  [main:Environment@100] - Client environment:java.vendor=Oracle Corporation
2017-02-15 09:57:15,740 [myid:] - INFO  [main:Environment@100] - Client environment:java.home=/usr/lib/jvm/java-7-openjdk-amd64/jre
2017-02-15 09:57:15,740 [myid:] - INFO  [main:Environment@100] - Client environment:java.class.path=/usr/local/zookeeper-3.4.9/bin/../build/classes:/usr/local/zookeeper-3.4.9/bin/../build/lib/*.jar:/usr/local/zookeeper-3.4.9/bin/../lib/slf4j-log4j12-1.6.1.jar:/usr/local/zookeeper-3.4.9/bin/../lib/slf4j-api-1.6.1.jar:/usr/local/zookeeper-3.4.9/bin/../lib/netty-3.10.5.Final.jar:/usr/local/zookeeper-3.4.9/bin/../lib/log4j-1.2.16.jar:/usr/local/zookeeper-3.4.9/bin/../lib/jline-0.9.94.jar:/usr/local/zookeeper-3.4.9/bin/../zookeeper-3.4.9.jar:/usr/local/zookeeper-3.4.9/bin/../src/java/lib/*.jar:/usr/local/zookeeper-3.4.9/bin/../conf:
2017-02-15 09:57:15,740 [myid:] - INFO  [main:Environment@100] - Client environment:java.library.path=/usr/java/packages/lib/amd64:/usr/lib/x86_64-linux-gnu/jni:/lib/x86_64-linux-gnu:/usr/lib/x86_64-linux-gnu:/usr/lib/jni:/lib:/usr/lib
2017-02-15 09:57:15,740 [myid:] - INFO  [main:Environment@100] - Client environment:java.io.tmpdir=/tmp
2017-02-15 09:57:15,740 [myid:] - INFO  [main:Environment@100] - Client environment:java.compiler=<NA>
2017-02-15 09:57:15,740 [myid:] - INFO  [main:Environment@100] - Client environment:os.name=Linux
2017-02-15 09:57:15,740 [myid:] - INFO  [main:Environment@100] - Client environment:os.arch=amd64
2017-02-15 09:57:15,740 [myid:] - INFO  [main:Environment@100] - Client environment:os.version=4.4.0-45-generic
2017-02-15 09:57:15,740 [myid:] - INFO  [main:Environment@100] - Client environment:user.name=root
2017-02-15 09:57:15,741 [myid:] - INFO  [main:Environment@100] - Client environment:user.home=/root
2017-02-15 09:57:15,741 [myid:] - INFO  [main:Environment@100] - Client environment:user.dir=/usr/local/zookeeper-3.4.9
2017-02-15 09:57:15,742 [myid:] - INFO  [main:ZooKeeper@438] - Initiating client connection, connectString=127.0.0.1:2181 sessionTimeout=30000 watcher=org.apache.zookeeper.ZooKeeperMain$MyWatcher@42e87d99
Welcome to ZooKeeper!
2017-02-15 09:57:15,765 [myid:] - INFO  [main-SendThread(127.0.0.1:2181):ClientCnxn$SendThread@1032] - Opening socket connection to server 127.0.0.1/127.0.0.1:2181. Will not attempt to authenticate using SASL (unknown error)
JLine support is enabled
2017-02-15 09:57:15,772 [myid:] - INFO  [main-SendThread(127.0.0.1:2181):ClientCnxn$SendThread@876] - Socket connection established to 127.0.0.1/127.0.0.1:2181, initiating session
[zk: 127.0.0.1:2181(CONNECTING) 0] 2017-02-15 09:57:15,791 [myid:] - INFO  [main-SendThread(127.0.0.1:2181):ClientCnxn$SendThread@1299] - Session establishment complete on server 127.0.0.1/127.0.0.1:2181, sessionid = 0x15a3f6beb3c0001, negotiated timeout = 30000

WATCHER::

WatchedEvent state:SyncConnected type:None path:null

[zk: 127.0.0.1:2181(CONNECTED) 0] 



```