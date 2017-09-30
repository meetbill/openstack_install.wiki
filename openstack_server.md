## openstack 相关服务

## 1 controller
### environment
* ntp
* MariaDB
* rabbitmq
* memcached
### keystone
------需连接数据库
### glance
------需要连接数据库(3306)/keystone(5000普通用户，35357admin)/memcached(11211)
### nova
* openstack-nova-api.service
* openstack-nova-consoleauth.service 
* openstack-nova-scheduler.service
* openstack-nova-conductor.service 
* openstack-nova-novncproxy.service
### neutron
* systemctl enable
* neutron-server.service
* neutron-linuxbridge-agent.service
* neutron-dhcp-agent.service 
* neutron-metadata-agent.service
* neutron-l3-agent.service(self-service网络时需要)
## 2 compute

### nova
* libvirtd.service 
* openstack-nova-compute.service
### neutron
* neutron-linuxbridge-agent.service
