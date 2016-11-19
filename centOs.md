# cenOs 的安装

1. 官网下载 centos镜像 并刻录到u盘

1. 机器启动 F2 进入boot界面 选择 startup 选择USB 启动 保存并启动

1. 进入centos的加载 语言选择 分区选择 用户名和密码设置 

1. 进入之后发现插入网线使用 ip a 命令没有ip地址：原因 没有启动网卡

```
vi /etc/sysconfig/network-scripts/ifcfg-enp2s0

HWADDR=00:E0:69:01:6A:96
TYPE=Ethernet
BOOTPROTO=dhcp
DEFROUTE=yes
PEERDNS=yes
PEERROUTES=yes
IPV4_FAILURE_FATAL=no
IPV6INIT=yes
IPV6_AUTOCONF=yes
IPV6_DEFROUTE=yes
IPV6_PEERDNS=yes
IPV6_PEERROUTES=yes
IPV6_FAILURE_FATAL=no
NAME=enp2s0
UUID=5b0a7d76-1602-4e19-aee6-29f57618ca01
ONBOOT=no

这里需要将设置  ONBOOT=yes

reboot 重启

重启之后使用 ip a 发现已经有 ip 了
``` 
1. 设置时间同步
```
查看时间 
date 

查看ntp
rpm -q ntp

时间同步
ntpdate -u cn.pool.ntp.org
```
1. yum 更新
```
yum update
```

1. 安装docker [参考](https://github.com/TuPengXiong/TuPengXiong.github.io/wiki/centOS%20docker%20install)
