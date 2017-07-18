## 提前准备

### 关掉 NetworkManager
```
systemctl stop NetworkManager
systemctl disable NetworkManager

systemctl stop firewalld
systemctl disable firewalld
```
### 配置网卡

小提示，虚拟机新增的网卡没有生成配置文件时可以使用 `#nmcli con`命令获取网卡的uuid
