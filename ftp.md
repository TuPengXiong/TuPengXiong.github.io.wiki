# FTP服务器搭建

1. 首先服务器要安装ftp软件,查看是否已经安装ftp软件下：
```  
   #which vsftpd
```   
如果看到有vsftpd的目录说明服务器已经安装了ftp软件
```
apt-get install vsftpd 
yum install vsftpd
```
2. 查看ftp 服务器状态     
```   
  #service vsftpd status
```
3. 启动ftp服务器    
``` 
   #service vsftpd start
```
4. 重启ftp服务器 
```
   #service vsftpd restart
```
5. 查看服务有没有启动
   
```
   #netstat -an | grep 21
   tcp        0      0 0.0.0.0:21                  0.0.0.0:*                   LISTEN
``` 
   如果看到以上信息，证明ftp服务已经开启。


6.如果需要开启root用户的ftp权限要修改以下两个文件
```
  #vi /etc/vsftpd.ftpusers  中注释掉root
  #vi /etc/vsftpd.user_list 中也注释掉root
``` 
 然后重新启动ftp服务。


7.下面是添加ftpuser用户，设置根目录为/home/u1,禁止此用户登录SSH的权限，并限制其访问其它目录。
```
1------
vim /etc/vsftpd.conf
chroot_list_enable=YES
# (default follows)
chroot_list_file=/etc/vsftpd.chroot_list

2-----添加u1用户，设置根目录为/home/u1,禁止此用户登录SSH的权限，并限制其访问其它目录
useradd -d /home/u1 -g ftp -s /sbin/nologin u1
3-----密码设置
passwd  u1
4----重启
service vsftpd restart
```
 