## 安装操作系统

* CentOS7.3 双网卡(两台)
* 安装时配置
    * Minimal Install
    * [timezone] Asia/Shanghai
    * [language] English

## 安装完操作系统后做的事情

### 配置网卡

小提示，虚拟机新增的网卡没有生成配置文件时可以使用 `#nmcli con`命令获取网卡的uuid

### 关掉 NetworkManager 和 防火墙
```
systemctl stop NetworkManager
systemctl disable NetworkManager

systemctl stop firewalld
systemctl disable firewalld
```

### 添加DNS

```
echo "nameserver 8.8.8.8" > /etc/resolv.conf
```