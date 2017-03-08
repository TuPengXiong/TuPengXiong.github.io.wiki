# apache geode 多机集群

### 思路:

1. Configuring Peer-to-Peer Discovery （配置对等发现）
1. 每台机器创建单独的locator（定位器） 
1. 配置网关发件人
1. Create Data Regions for Multi-site Communication（创建多站点通信的数据区域） 
1. 配置网关接收器
1. 以正确的顺序启动分布式系统成员进程（首先是定位器，然后是数据节点），以确保高效地发现WAN资源
1. （可选）部署自定义冲突解决程序以处理解决在通过WAN应用事件时检测到的潜在冲突。请参阅解决冲突事件
1. （可选）部署WAN过滤器以确定通过WAN分发的事件，或者在WAN上分发事件时修改事件。请参阅过滤多站点（WAN）分发的事件
1. （可选）使用配置多站点（WAN）事件队列中的说明配置网关发送方队列的持久性，绑定和/或分派器线程


### 实施（采用 docker实施 两容器模拟多机）
* docker 获取 apachegeode/geode
```
sudo docker pull apachegeode/geode
```

* 开启 apachegeode/geode 容器 geode-1
```
sudo docker run -itd --name geode-1 apachegeode/geode 
```
* 开启 apachegeode/geode 容器 geode-2
```
sudo docker run -itd --name geode-2 apachegeode/geode 
```