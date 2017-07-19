## 端口占用情况

端口情况可以使用ss -tanp命令进行查看

监听的所有端口`ss -tanp | grep LISTEN`

### 基础服务

> * 22	        --SSH
> * 3306	--MariaDB（MySQL）
> * 27017	--MongoDB(Telemetry计量数据收集服务，没有进行安装)
> * 5672、25672	--RabbitMQ(nova计算服务需要,以及neutron的linux_bridge代理需要)
> * 11211       --Memcached(horizon界面服务需要)

### keystone

> * 35357  --admin
> * 5000   --user

### glance

> * 9191   --Glance Registry
> * 9292   --Glance API

### neutron

> * 9696 --neutron

### nova

> * 6080   --nova-novncproxy
> * 8774、8775 --nova-api