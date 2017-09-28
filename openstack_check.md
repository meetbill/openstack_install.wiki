## openstack 检查

```
# (1)读取变量
. /etc/openstack-control-script-config/admin-openrc 

# (2)查看网络
openstack network agent list

# (3)查看nova
openstack compute service list
```