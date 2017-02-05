### 禅道是一个项目管理软件 [官网](http://www.zentao.net/)

# 禅道的安装 （开源版）

1. 官网下载 ZenTaoPMS.9.0.stable.zbox_64.tar.gz 9.0版本的开源禅道包

1. 解压 tar -zvxf ZenTaoPMS.9.0.stable.zbox_64.tar.gz

1. sudo mv zbox/ /opt/ 将解压的文件放到 /opt 目录下

1. 修改端口 /opt/zbox/etc/apache/httpd.conf 第五行 货使用以下命令 启动禅道
```
/opt/zbox/zbox -ap 1880 -mp 3306 start

ap 端口号 默认80
mp mysql 的端口号 默认3306
```

### 检验禅道是否已经开启  访问
```
http://127.0.0.1:1880/
```

### 进入后选择开源版 需要登录 添加用户 
```
cd /opt/zbox/auth
./adduser.sh
输入用户名和密码  admin adminadmin
使用admin adminadmin登录
```


