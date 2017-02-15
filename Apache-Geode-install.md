# Apache Geode install

## 特性
1. High Read-and-Write Throughput //高读写吞吐量
1. Low and Predictable Latency //低和可预测的延迟
1. High Scalability //高扩展性
1. Continuous Availability //连续可用性
1. Reliable Event Notifications //可靠的事件通知
1. Parallelized Application Behavior on Data Stores //并行应用程序的行为的数据存储
1. Shared-Nothing Disk Persistence //无共享磁盘持久性
1. Reduced Cost of Ownership //降低所有权成本
1. Single-Hop Capability for Client/Server //客户/服务器的单跳能力
1. Client/Server Security //客户/服务器安全
1. Multisite Data Distribution //多点数据分布
1. Continuous Querying //连续查询

## 环境要求

1. jdk8 及以上
1. 系统时间同步正确 比如使用 Network Time Protocol (NTP) 
1. 主机名和主机文件正确 影响 ```gfsh```
1. 取消 SYN cookies 
```
编辑 /etc/sysctl.conf
net.ipv4.tcp_syncookies = 0
重启
sysctl -p
```

## 安装 
1. JDK 环境配置
```
export JAVA_HOME=/usr/local/jdk1.8.0_60/
export PATH=$JAVA_HOME/bin:$PATH
source /etc/profile
```
1. 下载 apache-geode包 http://geode.incubator.apache.org/
```
apache-geode-1.0.0-incubating.tar.gz
```
1. 解压 添加环境变量 检验
```
tar -zvxf apache-geode-1.0.0-incubating.tar.gz 

export APACHE_GEODE_HOME=/usr/local/apache-geode-1.0.0-incubating/
export PATH=$APACHE_GEODE_HOME/bin:$PATH 
source /etc/profile
```
1. 检验
```
gfsh version
出现版本
1.0.0-incubating
```

## 使用 ```gfsh``` 启动服务