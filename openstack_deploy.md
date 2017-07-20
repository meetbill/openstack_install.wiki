## 部署openstack
### 下载

```
git clone https://github.com/BillWang139967/openstack_install.git
```

### 部署 controller 节点
 
#### (1)修改配置文件
```
openstack_install/etc/main-config.rc.
```
修改
```
# controller IP
CONTROLLER_NODES_IP="192.168.1.32"
# computer IP
COMPUTE_NODES_IP="192.168.1.128"
# provider 物理网卡名称
PROVIDER_INTERFACE="ens36"
```
#### (2)执行安装
```
#bash main-installer.sh controller
```
### 部署 compute  节点
```
#bash main-installer.sh compute
```