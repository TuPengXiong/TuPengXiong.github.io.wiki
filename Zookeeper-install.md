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

5 第4 步连接到服务器之后

```
查看命令：
[zkshell: 0] help
ZooKeeper host:port cmd args
        get path [watch]
        ls path [watch]
        set path data [version]
        delquota [-n|-b] path
        quit
        printwatches on|off
        createpath data acl
        stat path [watch]
        listquota path
        history
        setAcl path acl
        getAcl path
        sync path
        redo cmdno
        addauth scheme auth
        delete path [version]
        setquota -n|-b val path
查看node 节点：
[zk: 127.0.0.1:2181(CONNECTED) 8] ls /
[zookeeper]

创建 node 节点：
[zk: 127.0.0.1:2181(CONNECTED) 8] crete zk_test my_data
Created /zk_test

查看node 节点：
[zk: 127.0.0.1:2181(CONNECTED) 8] ls /
[zookeeper,zk_test]

获取node节点信息:
[zk: 127.0.0.1:2181(CONNECTED) 8] get /zk_test
my_data
cZxid = 5
ctime = Fri Jun 05 13:57:06 PDT 2009
mZxid = 5
mtime = Fri Jun 05 13:57:06 PDT 2009
pZxid = 5
cversion = 0
dataVersion = 0
aclVersion = 0
ephemeralOwner = 0
dataLength = 7
numChildren = 0

改变node节点信息
[zk: 127.0.0.1:2181(CONNECTED) 10] set /zk_test junk
cZxid = 0x4
ctime = Wed Feb 15 10:00:22 CST 2017
mZxid = 0x5
mtime = Wed Feb 15 10:07:25 CST 2017
pZxid = 0x4
cversion = 0
dataVersion = 1  //数据版本修改
aclVersion = 0
ephemeralOwner = 0x0
dataLength = 4  //数据长度改变
numChildren = 0

删除node节点信息
delete /zk_test
```

6 单击集群配置文件 conf/zoo.cfg
```
单机：
tickTime=2000
dataDir=/var/lib/zookeeper
clientPort=2181

集群：
tickTime=2000
dataDir=/var/lib/zookeeper
clientPort=2181
initLimit=5
syncLimit=2
server.1=zoo1:2888:3888
server.2=zoo2:2888:3888
server.3=zoo3:2888:3888
```