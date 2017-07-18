## 端口占用情况

端口情况可以使用ss -tanp命令进行查看

监听的所有端口`ss -tanp | grep LISTEN`

### keystone

> * 35357  --admin
> * 5000   --user

### glance

> * 9191   --Glance Registry
> * 9292   --Glance API