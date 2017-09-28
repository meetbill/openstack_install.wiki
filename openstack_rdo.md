# rdo 安装(快速体验)

## 安装 ocata

```
yum install -y https://rdoproject.org/repos/rdo-release.rpm
yum install -y centos-release-openstack-ocata
yum install -y openstack-packstack
```
生成RDO配置文件
```
packstack --gen-answer-file my_answers.txt
```
修改配置文件
```
< CONFIG_CINDER_INSTALL=n
< CONFIG_SWIFT_INSTALL=n
< CONFIG_CEILOMETER_INSTALL=n
< CONFIG_AODH_INSTALL=n
< CONFIG_GNOCCHI_INSTALL=n
```
进行部署
```
packstack --answer-file my_answers.txt
```