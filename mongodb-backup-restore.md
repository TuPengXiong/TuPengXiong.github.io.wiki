#mongodb 数据备份
* 查看当前使用的数据库

`db.getName()`

* 将指定机器上的数据库的数据克隆到当前数据库

`db.cloneDatabase(“127.0.0.1”);` 

* 将本机的mydb的数据复制到temp数据库中

`db.copyDatabase("mydb", "temp", "127.0.0.1");`