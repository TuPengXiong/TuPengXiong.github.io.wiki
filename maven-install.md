* 下载maven的 http://maven.apache.org/download.cgi 的文件包
```
	apache-maven-3.3.9-bin.tar.gz
```

* 将 apache-maven-3.3.9-bin.tar.gz移动到/usr/local目录下
```
mv apache-maven-3.3.9-bin.tar.gz /usr/local/
```

* 将 apache-maven-3.3.9-bin.tar.gz 解压
```
tar -zvxf apache-maven-3.3.9-bin.tar.gz 
```

* 设置maven的环境变量 

vim /etc/profile 加入以下两行
```
export MAVEN_HOME=/usr/local/apache-maven-3.3.9
export PATH=$PATH:${MAVEN_HOME}/bin
```

* 验证是否成功

mvn --version

```
Maven home: /usr/local/apache-maven-3.3.9
Java version: 1.8.0_101, vendor: Oracle Corporation
Java home: /usr/local/jdk1.8.0_101/jre
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "3.13.0-86-generic", arch: "amd64", family: "unix"
```




