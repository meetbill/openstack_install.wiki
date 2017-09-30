## 部署openstack
### 下载

```
git clone https://github.com/BillWang139967/openstack_install.git
```

### 1 部署 controller 节点
 
#### (1)修改配置文件
```
openstack_install/etc/main-config.rc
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
#bash main-installer.sh controller install
```
### 2 部署 compute  节点

#### (1)修改主机名
```
#hostnamectl set-hostname  compute1
```
注:如果是第二台计算节点，则主机名修改为`compute2`

#### (2)执行安装

计算节点是通过`主机名`来判断执行的机器是哪台的compute
```
#bash main-installer.sh compute install
```
#### 如何在已装compute的机器上重新安装

比如修改 compute1 物理机IP时，可以修改配置文件后，再执行以下操作
```
#rm -rf /etc/openstack-control-script-config
#bash main-installer.sh compute
```