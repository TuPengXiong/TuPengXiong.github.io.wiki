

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

```
  1  hostname redis-3
    2  vim /etc/hosts
    3  exit
    4  scp root@172.16.0.220:/usr/local/redis-4.0.1.tar.gz /usr/local/
    5  yum udpate
    6  ping baidu.com
    7  cd /usr/local/
    8  ll
    9  tar -zxvf redis-4.0.1.tar.gz
   10  exit
   11  export LANG="en_US.UTF-8";export LANGUAGE="en_US.UTF-8";top
   12  ssh root@172.16.0.212
   13  ssh root@172.16.0.210
   14  ssh root@172.16.0.215
   15  ssh root@172.16.0.212
   16  top
   17  top
   18  yum update
   19  Ym@2019Zhangyuge
   20  ls
   21  cd /usr/local/redis-4.0.1
   22  ll
   23  yum install lrzsz
   24  cd ../
   25  mv redis-4.0.1 redis
   26  cd redis
   27  yum install gcc-c++
   28  make install PREFIX=/usr/local/redis
   29  ls
   30  pwd
   31  scp -r root@172.16.0.212:/usr/local/redis/cluster-conf/ ./
   32  ll
   33  cd cluster-conf/
   34  ll
   35  ls
   36  cd ../
   37  cd bin/
   38  /usr/local/redis/bin/redis-server /usr/local/redis/cluster-conf/7001/redis.conf 
   39  /usr/local/redis/bin/redis-server /usr/local/redis/cluster-conf/7002/redis.conf 
   40  /usr/local/redis/bin/redis-trib.rb create --replicas 1 172.16.0.210:7001 172.16.0.210:7002 172.16.0.212:7001 172.16.0.212:7002 172.16.0.215:7001 172.16.0.215:7002
   41  locate redis-trid
   42  locate redis-trib
   43  yum install ruby
   44  yum install ruby-gem
   45  yum install gem-redis
   46  ping baidu.com
   47  export LANG="en_US.UTF-8";export LANGUAGE="en_US.UTF-8";top
   48  ps -ef|grep redis
   49  cd /usr/local/redis/cluster-conf/7001
   50  ll
   51  ls -al
   52  cat redis.conf 
   53  cat nodes.conf 
   54  ll
   55  cat redis.log 
   56  gem source -a https://gems.ruby-china.org
   57  cd ../../
   58  ll
   59  ls
   60  cd src/
   61  ll
   62  pwd
   63  /usr/local/redis/src/redis-trib.rb create --replicas 1 172.16.0.210:7001 172.16.0.210:7002 172.16.0.212:7001 172.16.0.212:7002 172.16.0.215:7001 172.16.0.215:7002
   64  redis-trib.rb:24:in `require': no such file to load -- rubygems (LoadError)
   65  yum install -y ruby
   66  yum install -y rubygems
   67  /usr/local/redis/src/redis-trib.rb create --replicas 1 172.16.0.210:7001 172.16.0.210:7002 172.16.0.212:7001 172.16.0.212:7002 172.16.0.215:7001 172.16.0.215:7002
   68  rvm install ruby-2.4.1
   69  yum  install ruby-2.4.1
   70  yum -y update
   71   curl -L get.rvm.io | bash -s stable
   72  gpg2 --keyserver hkp://pool.sks-keyservers.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB
   73   curl -L get.rvm.io | bash -s stable
   74  rvm -v
   75  umask u=rwx,g=rwx,o=rx
   76  rvm -v
   77  source /usr/local/rvm/scripts/rvm
   78  rvm -v
   79  rvm list known
   80  rvm install 2.4.1
   81  ruby -v
   82  /usr/local/redis/src/redis-trib.rb create --replicas 1 172.16.0.210:7001 172.16.0.210:7002 172.16.0.212:7001 172.16.0.212:7002 172.16.0.215:7001 172.16.0.215:7002
   83  gem install redis
   84  gem install redis-4.0.1
   85  /usr/local/redis/src/redis-trib.rb create --replicas 1 172.16.0.210:7001 172.16.0.210:7002 172.16.0.212:7001 172.16.0.212:7002 172.16.0.215:7001 172.16.0.215:7002

```