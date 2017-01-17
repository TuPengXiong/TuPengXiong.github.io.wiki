# 安装mysql 
```
sudo docker run -itd --name mysql \
-e MYSQL_ROOT_PASSWORD=mysql \
-v /home/tpx/mysql:/etc/mysql/conf.d  \
mysql

```
# 进入容器
```
sudo docker exec -it mysql bash
```

# 进入mysql
```
mysql -u root -p mysql
``` 

# 创建数据库 
```
drop database test
//删除数据库
create database test;
```

# 使用哪个数据库
```
use test
```

# 创建表 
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

# 存储过程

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
