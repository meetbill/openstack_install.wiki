## openstack 和 kvm

KVM 是最底层的 hypervisor，是用来模拟 CPU 的运行，一个用户能在 KVM 上完成虚拟机的操作还需要 network 及周边的 I/O 支持，所以便借鉴了qemu 进行一定的修改，形成 qemu-kvm。但是 openstack 不会直接控制 qemu-kvm，会用一个 libvirt 的库去间接控制 qemu-kvm。qemu-kvm 的地位就像底层驱动来着。

## 不同点

* kvm 是和主机同网段的，网络结构比较简单
* openstack 管理网络和虚拟机网络是两个网段，这两个网段是不通的，也就使得网络这块比较复杂