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