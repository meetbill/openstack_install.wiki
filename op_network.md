# CentOS7 Failed to start LSB: Bring up/down networking

在centos7系统下执行：
systemctl status network。
显示有如题的错误信息。

解决：
在日志文件中查看具体的错误原因：
```
# cat /var/log/messages |grep network
```
然后根据日志中的提示进行解决