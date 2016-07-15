

# Ubuntu 16.04

1. 官网下载[mongodb](https://www.mongodb.com/)

   在这里下的是：mongodb3.2.8

   https://fastdl.mongodb.org/linux/mongodb-linux-x86_64-amazon-3.2.8.tgz
2. 解压文件
    ```
    tar  -zvxf mongodb-linux-x86_64-amazon-3.2.8.tgz
    ```
3. 在解压的 mongodb-linux-x86_64-amazon-3.2.8文件夹中的`bin`目录下执行下面的命令

   ```sudo ./mongod --dbpath=/usr/local/db --logpath=/usr/local/log/mongodb.log```

  *  --dbpath 数据库路径
  *  --logpath 数据库日志路径

