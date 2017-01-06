#Jenkins 的安装

https://wiki.jenkins-ci.org/display/JENKINS/Installing+Jenkins+on+Ubuntu

* 添加jenkins的来源
```
wget -q -O - https://pkg.jenkins.io/debian/jenkins-ci.org.key | sudo apt-key add -
sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
sudo apt-get update
sudo apt-get install jenkins
```

* 安装jenkins
```
sudo apt-get update
sudo apt-get install jenkins
```