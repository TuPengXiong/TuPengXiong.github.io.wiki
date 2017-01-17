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
```


