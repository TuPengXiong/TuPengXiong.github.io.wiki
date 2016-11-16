# 负载均衡

```
server {
                listen 80;
                server_name localhost;
                location  =/15672 {
                     proxy_pass http://blance15672;
                }
		location  =/15675 {
                     proxy_pass http://blance15675;
                } location =/5672 {
                     proxy_pass http://blance5672;
                }
		 location =/5671 {
                     proxy_pass http://blance5671;
                }
		 location  =/8883 {
                     proxy_pass http://blance8883;
                }
		 location  =/1883 {
                     proxy_pass http://blance1883;
                }
	
        }
 
upstream blance15672{
       server 192.168.0.13:15672 weight=5;
}
upstream blance15675{
       server 192.168.0.13:15675 weight=5;
}
upstream blance5671{
       server 192.168.0.13:5671 weight=5;
}
upstream blance5672{
       server 192.168.0.13:5672 weight=5;
}
upstream blance1883{
       server 192.168.0.13:1883 weight=5;
}
upstream blance8883{
       server 192.168.0.13:8883 weight=5;
}


```