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