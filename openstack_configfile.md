## openstack 控制节点配置文件

### neutron

#### Linuxbridge

/etc/neutron/plugins/ml2/linuxbridge_agent.ini

## openstack 计算节点配置文件

计算节点连接控制节点时，openstack-nova-compute.service(计算) 和 neutron-linuxbridge-agent.service(网络)需要连接控制节点的RabbitMQ 和keystone服务
### nova
```
/etc/nova/nova.conf
```
### neutron
```
/etc/neutron/neutron.conf
```
#### Linuxbridge
```
/etc/neutron/plugins/ml2/linuxbridge_agent.ini
```

