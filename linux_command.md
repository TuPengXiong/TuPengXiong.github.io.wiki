#Linux 常用命令

 * 查看Linux的版本
```
 cat /proc/version 
```
 * 结果
```
Linux version 3.16.0-77-generic (buildd@lgw01-09)
 
(gcc version 4.8.4 (Ubuntu 4.8.4-2ubuntu1~14.04.3) )

 #99~14.04.1-Ubuntu SMP Tue Jun 28 19:17:10 UTC 2016
```
[参考]（http://blog.chinaunix.net/uid-30592332-id-5748825.html）

1、ubuntu默认运行级别为2（runlevel），所以在/etc/rc2.b中S开头的链接文件（连接到/etc/init.d）就是自启动项。不想开机自动启动可以把S开头的文件重命名或删除，重命名好一些，万一哪天又想自启动了呢..注意到所有rc.d中都有S99rc.local，意味着rc.local是99号启动，一般用来为用户自己编辑启动项。

2、开机启动要读/etc/init文件夹中的配置文件，进入etc/init中发现有.conf，果断把start on那行注释掉就不会自启动了。
在管理tftp，ftp，nfs时，通过第一种方法可以管理nfs，tftp和ftp的管理要用第二种方法，其他服务比如oracle、mysql等一系列服务的自启动应该大同小异。

PS：有一款专门管理linux应用自启动的软件：sysv-rc-conf。它的关闭自启动运行机制为将链接文件S改为K。所以不能保证对所有应用有效。