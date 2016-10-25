#ubuntu 14.04 docker的安装

 * docker文件的下载 http://www.docker.com/products/docker#/linux
   
   进入下载页面选择ubuntu14.04
 
 * docker ubuntu kernel 最小为 3.10 

```
查看kernel版本 
uname -r
4.4.0-38-generic
```

  * 更新APT源

```
 sudo apt-get update
 sudo apt-get install apt-transport-https ca-certificates
```
  * 添加一个新的GPG
```
sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
```





 