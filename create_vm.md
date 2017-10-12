## 创建虚拟机

<!-- vim-markdown-toc GFM -->
* [创建网络](#创建网络)
    * [修改脚本文件](#修改脚本文件)
    * [创建特定网络](#创建特定网络)
* [创建虚拟机](#创建虚拟机)

<!-- vim-markdown-toc -->
## 创建网络

### 修改脚本文件
在 controller 机器上执行以下脚本，进行创建网络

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
### 创建特定网络

* 创建 `provider`  网络时，执行 `bash create_net.sh provider`
* 创建 `selfservice`  网络时，执行 `bash create_net.sh selfservice`
## 创建虚拟机

* (1)修改本地 windows 机器 hosts 文件，添加`controller`记录，可以使用此工具[修改windows hosts文件程序](https://github.com/BillWang139967/windows_tools)
  * 此操作主要是查看创建的虚拟机的控制台vnc时使用
* (2)使用demo账户登陆web控制台，`http://controller/dashboard/` 进行创建机器