#Grails在Ubuntu环境的配置


[Grais2.4.5二进制压缩包下载](http://dist.springframework.org.s3.amazonaws.com/release/GRAILS/grails-2.4.5.zip)

* 下载完成后解压 tar zcvf grails-2.4.5.zip

###设置Grails的环境变量
* EXPORT GRAILS_HOME="Grails解压的路径"
* EXPORT PATH="$PATH:$GRAILS_HOME/bin"

*** 注意：关机后此环境变量会失效

###检验Grails环境是否配置好
* 运行命令 grails