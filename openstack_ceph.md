## openstack 与 ceph

openstack 主要有 3 个组件可以和 ceph 对接
 
* Glance: Openstack 的镜像管理组件，和 Ceph 对接之后镜像存储在 Ceph 集群里面
* Cinder：Openstack 的云硬盘组件，和 Ceph 对接之后云硬盘将存储在 Ceph 集群里面
* Nova：Openstack 的计算资源组件，和Ceph 对接之后云主机的系统卷将会存储在 Ceph 集群里面

 