

```
 make 
 cd src 
 make install 
 mkdir -p /usr/local/redis/bin
 mkdir -p /usr/local/redis/etc
 mv mkreleasehdr.sh redis-benchmark redis-check-aof redis-cli redis-server /usr/local/redis/bin
 cd ../
 mv redis.conf etc/
 vim /etc/redis.conf
```