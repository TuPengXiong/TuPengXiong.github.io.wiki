## 安装mysql
```    
    5  yum update
    6  yum list installed | grep mysql
    7  yum -y remove mysql-libs.x86_64 5.1.73-8.el6_8 
    8  yum list installed | grep mysql
    9  cd /usr/local/
   10  wget http://repo.mysql.com/mysql-community-release-el6-5.noarch.rpm
   11  ls
   12  rpm -ivh mysql-community-release-el6-5.noarch.rpm
   13  yum list installed | grep mysql
   14  yum repolist all | grep mysql
   15  yum install mysql-community-server
   16  service mysqld start
   17  /usr/bin/mysqladmin -u root password '@2019_888'
```
## 主库
```
CREATE USER 'slave'@'172.16.0.211' IDENTIFIED BY 'slave';

GRANT REPLICATION SLAVE ON *.* TO 'slave'@'172.16.0.211';

FLUSH PRIVILEGES;

SHOW MASTER STATUS;
```
## 从库
```
show slave status;

stop slave;

change master to master_host='172.16.0.216',master_user='slave',master_password='slave',master_log_file='mysql-bin.000001', master_log_pos=1902;

start slave;
```

## 权限
```
grant select,delete,update on *.* to java@"172.16.0.%" identified by "@2019YmKJ";
FLUSH PRIVILEGES;
```