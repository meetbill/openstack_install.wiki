 # openstack(Ocata) 生产实践

## 目录
<!-- vim-markdown-toc GFM -->
* [1 openstack 基础篇](#1-openstack-基础篇)
* [2 openstack 部署篇](#2-openstack-部署篇)
* [3 openstack 使用篇](#3-openstack-使用篇)
* [4 openstack 原理篇](#4-openstack-原理篇)
* [5 openstack 运维篇](#5-openstack-运维篇)
* [6 openstack 源码篇](#6-openstack-源码篇)
* [7 其他](#7-其他)
* [8 比较好的参考资料](#8-比较好的参考资料)

<!-- vim-markdown-toc -->

OpenStack 是一个云平台管理的项目，它不是一个软件，主要参考亚马逊 AWS，由很多其他开源软件整合而成的。

## 1 openstack 基础篇

> * [openstack 版本](https://github.com/BillWang139967/openstack_install/wiki/openstack_version)
> * [openstack 端口](https://github.com/BillWang139967/openstack_install/wiki/openstack_port)
> * [openstack 配置文件位置](https://github.com/BillWang139967/openstack_install/wiki/openstack_configfile)
> * [openstack 服务部署顺序及依赖关系](https://github.com/BillWang139967/openstack_install/wiki/openstack_server)
> * [openstack 服务数据存储位置](https://github.com/BillWang139967/openstack_install/wiki/openstack_data)

## 2 openstack 部署篇
Centos7.3 上部署 ocata

> * 阅读
>   * [官方部署手册 ocata](https://docs.openstack.org/ocata/install-guide-rdo/)
>   * [项目结构](https://github.com/BillWang139967/openstack_install/wiki/openstack_deploy_arch)
> * 部署实践
>   * [部署实践 -- 部署前准备](https://github.com/BillWang139967/openstack_install/wiki/ready)
>   * [部署实践 -- 进行部署](https://github.com/BillWang139967/openstack_install/wiki/openstack_deploy)
>   * [部署实践 -- 查看服务状态](https://github.com/BillWang139967/openstack_install/wiki/openstack_check)
>   * [部署实践 -- 创建虚拟机](https://github.com/BillWang139967/openstack_install/wiki/create_vm)
> * 其他部署方法
>   * [RDO](https://github.com/BillWang139967/openstack_install/wiki/openstack_rdo)

## 3 openstack 使用篇
> * 使用
>   * [创建常用实例类型]
>   * [日常使用镜像]
>   * [openstack 和 ceph 对接](https://github.com/BillWang139967/openstack_install/wiki/openstack_ceph)
>   * [公网访问 openstack 中的虚拟机](https://github.com/BillWang139967/openstack_install/wiki/public_network_access_vm)
>   * [虚拟机访问](https://github.com/BillWang139967/openstack_install/wiki/openstack_vm_use)
> * 定制
>   * [定制 Horizon](https://github.com/BillWang139967/openstack_install/wiki/horizon_customization)
> * 安全
>   * [虚拟机安全管理工具](https://github.com/BillWang139967/shell_menu)
## 4 openstack 原理篇
> * [openstack 和 kvm](https://github.com/BillWang139967/openstack_install/wiki/openstack_kvm)
> * [创建虚拟机流程及镜像变化过程](https://github.com/BillWang139967/openstack_install/wiki/doc_create_vm)
> * [neutron](https://github.com/BillWang139967/openstack_install/wiki/openstack_neutron)
>   * [linux bridge](https://github.com/BillWang139967/openstack_install/wiki/linux_bridge)
>   * [网卡之混杂模式](https://github.com/BillWang139967/openstack_install/wiki/openstack_if_promisc)
> * nova
>   * [metadata](https://github.com/BillWang139967/openstack_install/wiki/openstack_nova_metadata)
>   * [通过 vnc 客户端连接 openstack 中的虚拟机](https://github.com/BillWang139967/openstack_install/wiki/openstack_nova_vnc)

## 5 openstack 运维篇

> * 部署相关
>   * [单独执行本项目中的脚本](https://github.com/BillWang139967/openstack_install/wiki/openstack_sub_deploy)
>   * [在部署完成的机器上修改物理机的 IP](https://github.com/BillWang139967/openstack_install/wiki/openstack_alter_ip)
> * 服务运行相关
>   * [查看 openstack 日志](https://github.com/BillWang139967/openstack_install/wiki/openstack_logs)
>   * [openstack issues](https://github.com/BillWang139967/openstack_install/wiki/openstack_issues)
>   * mysql
>     * [to many connections](https://github.com/BillWang139967/openstack_install/wiki/mysql_to_many_connections)
## 6 openstack 源码篇
> * [openstak 组件工作流程--推荐](https://github.com/int32bit/openstack-workflow)

## 7 其他
> * 【提交 bug】[提交 openstack bug](https://launchpad.net/openstack)
> * 【转载】[如何学习 OpenStack](http://www.chenshake.com/learn-how-openstack/)
> * 【todo】[待做事项](https://github.com/BillWang139967/openstack_install/wiki/todo)

## 8 比较好的参考资料

> * [tigerlinux](https://github.com/tigerlinux)
> * [awesome-openstack](https://github.com/ntk148v/awesome-openstack)
