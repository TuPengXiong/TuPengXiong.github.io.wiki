# centOS docker 安装

* yum 更新

```
 sudo yum update
```

* Add the yum repo 
```
sudo tee /etc/yum.repos.d/docker.repo <<-'EOF'
[dockerrepo]
name=Docker Repository
baseurl=https://yum.dockerproject.org/repo/main/centos/7/
enabled=1
gpgcheck=1
gpgkey=https://yum.dockerproject.org/gpg
EOF
```

* Install the Docker package 
```
sudo yum install docker-engine
```

*  启动 docker service.
```
sudo systemctl enable docker.service
```
*  启动 docker 
```
sudo systemctl start docker
```

* 测试 

```
# 下载 rabbitmq 镜像 端口映射 fork 运行
docker run -itd -p 8883:8883 -p 1883:1883 -p 5617:5671 -p 5672:5672 -p 4369:4369 -p 25672:25672 docker.io/rabbitmq
```

* docker ps 
```
1b7b52b7fb40        docker.io/rabbitmq   "docker-entrypoint.sh"   2 minutes ago       Up 2 minutes        0.0.0.0:1883->1883/tcp, 0.0.0.0:4369->4369/tcp, 0.0.0.0:5672->5672/tcp, 0.0.0.0:8883->8883/tcp, 0.0.0.0:25672->25672/tcp, 0.0.0.0:5617->5671/tcp   sad_kare
```

* 加载rabbitmq的mqtt插件
```
docker exec -it  1b7b52b7fb40 rabbitmq-plugins enable rabbitmq_mqtt
```