#Grails在Ubuntu环境的配置


[Grais2.4.5二进制压缩包下载](http://dist.springframework.org.s3.amazonaws.com/release/GRAILS/grails-2.4.5.zip)

* 下载完成后解压 tar zcvf grails-2.4.5.zip

###设置Grails的环境变量

` EXPORT GRAILS_HOME="Grails解压的路径"`

` EXPORT PATH="$PATH:$GRAILS_HOME/bin"`

* 注意：关机后此环境变量会失效，如果需要永久配置，需要在 /etc/profile文件加入一下环境配置：

`export GRAILS_HOME=/tpx/data/grails-2.4.5`

`export PATH="$JAVA_HOME/bin:$GRAILS_HOME/bin:$PATH" `

###使配置文件立即永久生效

`source /etc/profile.d/bash_completion.sh`  

###检验Grails环境是否配置好
* 运行命令 grails
  会出现一些Grails配置信息的加载和如下命令：
  
  `grails>`

到这里，已经配置成功了.