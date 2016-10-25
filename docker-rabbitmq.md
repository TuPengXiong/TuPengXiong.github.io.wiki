# docker rabbitmq  

* 下载rabbitmq
```
sudo docker pull hub.c.163.com/library/rabbitmq:latest
```

* 显示images 
```
sudo docker images
REPOSITORY                       TAG           IMAGE ID            CREATED           SIZE
mysql                            latest        cf725f136fd2        3 days ago        383.4 MB
hub.c.163.com/library/rabbitmq   latest        0463354ada4d        9 weeks ago       180.8 MB
hello-world                      latest        c54a2cc56cbb        3 months ago      1.848 kB

```

* 进入docker 容器 bash命令进入

``
sudo docker run -t -i rabbitmq /bin/bash
``



```
强制删除容器
sudo docker rm -f container
强制删除镜像
sudo docker rmi -f image
```