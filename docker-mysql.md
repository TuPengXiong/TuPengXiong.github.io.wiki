#安装mysql 
```
sudo docker run -itd --name mysql \
-e MYSQL_ROOT_PASSWORD=mysql \
-v /home/tpx/mysql:/etc/mysql/conf.d  \
mysql

```