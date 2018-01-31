## 数据存储位置
<!-- vim-markdown-toc GFM -->
* [1 说明](#1-说明)
* [2 基础服务数据存储位置](#2-基础服务数据存储位置)
    * [2.1 mysql](#21-mysql)
    * [2.2 rabbitmq](#22-rabbitmq)
* [3 openstack 服务数据存储位置](#3-openstack-服务数据存储位置)
    * [3.1 glance](#31-glance)
    * [3.1 nova](#31-nova)
    * [3.2 cinder](#32-cinder)

<!-- vim-markdown-toc -->

## 1 说明
了解此节内容是为了后期数据迁移时做准备

## 2 基础服务数据存储位置

### 2.1 mysql
```
/var/lib/mysql/
```
### 2.2 rabbitmq
```
/var/lib/rabbitmq
```
## 3 openstack 服务数据存储位置
### 3.1 glance 

> * /var/lib/glance/images 存放镜像/实例快照(实例快照也作为镜像进行存放)
### 3.1 nova 
> * /var/lib/nova
### 3.2 cinder
> * /var/lib/cinder
>   * /var/lib/cinder/conversion 镜像转换为卷的临时存放目录(/etc/cinder/cinder.conf 中的 image_conversion_dir 配置项)