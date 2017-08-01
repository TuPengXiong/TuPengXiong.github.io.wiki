# 安装mysql docker
```
sudo docker run -itd --name mysql \
-e MYSQL_ROOT_PASSWORD=mysql \
-v /home/tpx/mysql:/etc/mysql/conf.d  \
mysql

```
## 进入容器
```
sudo docker exec -it mysql bash
```

## 进入mysql
```
mysql -u root -p mysql
``` 

# 创建数据库 
```
drop database test
//删除数据库
create database test;
```

## 使用哪个数据库
```
use test
```

## 创建表 
```
create table user
(
id int not null,
username varchar(255) NOT NULL,
password varchar(255) NOT NULL,
primary key(id)
)
//添加主键 
alter table user add primary key(id)
//删除主键
alter table user drop primary key
//删除表
drop table user;
//描述表
desc user;
//显示当前数据库有哪些表
show tables;
//表添加数据
insert into user values(100000,"tpx","tpx");
insert into user values(100001,"tpx1","tpx1");
insert into user values(100002,"tpx2","tpx2");
```

## 存储过程

```
//创建存储过程 OUT|IN|INOUT
DELIMITER $$

CREATE PROCEDURE `user_count` (OUT s int)
BEGIN
select count(*) into s from user;
END

//查看储存过程
show create procedure user_count;
//查看储存函数
show create function user_count;
删除存储过程：
drop procedure user_count;

//使用存储过程
SET @p_in=1; 
CALL user_count(@p_in)

//获取结果
select @p_in
```


## 备份MySQL数据库的命令
```
mysqldump -hhostname -uusername -ppassword databasename > backupfile.sql
```
## 备份MySQL数据库为带删除表的格式，能够让该备份覆盖已有数据库而不需要手动删除原有数据库。
```
mysqldump -–add-drop-table -uusername -ppassword databasename > backupfile.sql
```
## 直接将MySQL数据库压缩备份
```
mysqldump -hhostname -uusername -ppassword databasename | gzip > backupfile.sql.gz
```
## 备份MySQL数据库某个(些)表
```
mysqldump -hhostname -uusername -ppassword databasename specific_table1 specific_table2 > backupfile.sql
```
## 同时备份多个MySQL数据库
```
mysqldump -hhostname -uusername -ppassword –databases databasename1 databasename2 databasename3 > multibackupfile.sql
```
## 仅仅备份数据库结构
```
mysqldump –no-data –databases databasename1 databasename2 databasename3 > structurebackupfile.sql
```
## 备份服务器上所有数据库
```
mysqldump –all-databases > allbackupfile.sql
```
## 还原MySQL数据库的命令
```
mysql -hhostname -uusername -ppassword databasename < backupfile.sql
```
## 还原压缩的MySQL数据库
```
gunzip < backupfile.sql.gz | mysql -uusername -ppassword databasename
```
## 将数据库转移到新服务器
```
mysqldump -uusername -ppassword databasename | mysql –host=*.*.*.* -C databasename
```

# mysql 安装 win10 系统

## 安装包下载
1. [官网下载链接](https://cdn.mysql.com//Downloads/MySQL-5.6/mysql-5.6.37-winx64.zip)
1. 5.6.37版本

## 安装
1. 环境变量PATH添加mysql   d:\mysql-5.6.37-winx64\bin
1. 管理员安装 mysql  否则启动报错
```
cmd 
mysqld -install
net start mysql
```

## 进入 mysql
```
mysql 此版本默认没有密码
mysql -uroot -p 

# 设置密码
UPDATE mysql.user SET PASSWORD=PASSWORD('root') WHERE USER='root';
flush privileges;
```