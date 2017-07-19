## 部署openstack
### 下载

```
git clone https://github.com/BillWang139967/openstack_install.git
```

### 部署 controller 节点
 
(1)修改配置文件
```
etc/main-config.rc.
```
(2)执行安装
```
#bash main-installer.sh controller
```
### 部署 compute  节点
```
#bash main-installer.sh compute
```