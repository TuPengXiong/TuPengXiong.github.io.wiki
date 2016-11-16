# 负载均衡

```
server {
                listen 80;
                server_name localhost;
                location  5672 {
                     proxy_pass http://balance;
                }
        }
 
upstream balance{
       server 192.168.0.13:5672 weight=5;
}
```