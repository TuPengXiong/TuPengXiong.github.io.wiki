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

# 创建数据库 删除数据库
```
drop database test
create database test;
```

# 创建表 删除表  添加主键 

```
create table user
(
id int not null,
username varchar(255) NOT NULL,
password varchar(255) NOT NULL,
primary key(id)
)
//删除主键
alter table user drop primary key
```


