## 项目框架

### 项目目录说明

```
openstack_install
.
├── etc
│   ├── httpd
│   │   └── 00-nova-placement-api.conf
│   ├── local_settings
│   ├── main-config.rc-------------------------【总配置文件】
│   ├── private.repo
│   └── wsgi-keystone.conf
├── main-installer.sh--------------------------【总执行脚本】
├── scripts
│   ├── compute--------------------------------【计算节点脚本】
│   │   ├── environment.sh
│   │   ├── install_neutron_linuxbridge.sh
│   │   ├── install_neutron_openvswitch.sh
│   │   └── install_nova.sh
│   └── controller-----------------------------【控制节点脚本】
│       ├── environment.sh
│       ├── install_cinder.sh
│       ├── install_glance.sh
│       ├── install_horizon.sh
│       ├── install_keystone.sh
│       ├── install_neutron_linuxbridge.sh
│       ├── install_neutron_openvswitch.sh
│       └── install_nova.sh
└── tools
    └── create_net.sh
```