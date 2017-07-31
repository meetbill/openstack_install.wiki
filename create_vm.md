## 创建虚拟机
### 创建网络

修改`openstack_install/tools/create_net.sh`配置文件

```
#########################################
# 本地物理网络(provider)起始IP
START_IP_ADDRESS=192.168.1.31
# 本地物理网络(provider)终止IP
END_IP_ADDRESS=192.168.1.40
DNS_RESOLVER=8.8.8.8
# 本地物理网络(provider)网关
PROVIDER_NETWORK_GATEWAY=192.168.1.1
PROVIDER_NETWORK_CIDR=192.168.1.0/24
#########################################
```
执行此脚本
### 创建虚拟机

* (1)使用demo账户登陆web控制台，`http://controller/dashboard/` 进行创建机器
