## linux_bridge

部署 openstack 后，创建完网络时，可以通过下面命令看到网桥

```
[root@localhost ~]# brctl  show
bridge name	  bridge id	      STP enabled     interfaces
brqe8f5001c-50	  8000.000c29033a80   no	      ens34
......................................................tap9f44921a-33
```