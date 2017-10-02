## 单独执行本项目中的脚本

### 使用场景

> * 进行对脚本进行二次开发
> * 安装完后修改了配置文件中的配置，进行再次安装

### 了解项目结构

阅读[项目结构](https://github.com/BillWang139967/openstack_install/wiki/openstack_deploy_arch)

### 单独执行脚本
说明
> * 确认 `/etc/openstack-control-script-config/` 目录下有配置文件
> * 项目目录中各节点下的安装脚本需读取`/etc/openstack-control-script-config/` 下配置文件
> * 执行各节点下的脚本时前需要确保 `environment.sh` 已进行安装
> * 项目目录中各节点下的安装脚本无关联

可以进入到脚本目录 `openstack_install/scripts/controller` 或者 `openstack_install/scripts/compute`目录下单独执行脚本

