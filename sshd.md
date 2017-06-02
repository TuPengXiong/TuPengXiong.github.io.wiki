# SSH隧道

如果远程服务器上正在运行的sshd，那么就有可能通过ssh来“隧道连通”某些服务。这个功能也许很有用，例如可对POP或者SMTP连接进行加密，即使该软件不直接支持加密通信。隧道是使用端口转发来创建客户端和服务器之间的连接。 客户端软件必须能够指定一个非标准的端口来连接，才能令其正常工作。
```
-L option, which allow the user to forward connections from local to remote
-R option, which allow the user to forward connections from remote to local
-D option, which permits dynamic port forwarding
-f option, which instructs ssh to put itself in the background after authentication. 
-g option, which permits other hosts to use port forwards
```
─────────────────────────────────
使用语法和基本范例: 
─────────────────────────────────

语法格式：[ -D  |  -L  |  -R ]
        [   帮定地址:   ]  转发端口 [ : 主机 : 主机端口 ]
        [ bind_address: ]  port     [ : host : hostport ]

 -D [bind_address:]port  动态正向代理转发
 -L [bind_address:]port:host:hostport 本地正向转发
 -R [bind_address:]port:host:hostport 远端反向转发

**注意: 请指定大于1024的监听端口，在Linux系统只有root才有权限指定小于1024的端口。**

其他常用参数: 
 -f Requests ssh to go to background just before command execution.
 -g Allows remote hosts to connect to local forwarded ports.
 -N Do not execute a remote command. 转发端口专用参数(protocol version 2 only).

简单用例：


建立连线到远端server，并正向转发本地的8080端口到远端主机的localhost的80端口：
```
 ssh jason@server -N -g -L 8080:localhost:80;#连接之后在前端运行；
 ssh jason@server -N -g -L 8080:localhost:80 -f;#连接之后转入后端运行;
```

建立连线到远端server，并反向转发远端的8080端口到本地主机(localhost)的80端口：
```
 ssh jason@server -N -g -R 8080:localhost:80;#连接之后在前端运行；
 ssh jason@server -N -g -R 8080:localhost:80 -f;#连接之后转入后端运行;
```