## 查看 OpenStack 日志

<!-- vim-markdown-toc GFM -->
* [1 日志说明](#1-日志说明)
    * [1.1 日志的位置](#11-日志的位置)
    * [1.2 日志的格式](#12-日志的格式)
* [2 常用日志](#2-常用日志)
    * [2.1 用户登陆 Horizon 日志](#21-用户登陆-horizon-日志)

<!-- vim-markdown-toc -->
## 1 日志说明
### 1.1 日志的位置

/var/log/对应服务目录下

如 Glance 的日志目录为 /var/log/glance

### 1.2 日志的格式

OpenStack 的日志格式都是统一的，如下

<时间戳><日志等级><代码模块><Request ID><日志内容><源代码位置>

简单说明一下
> * 时间戳      日志记录的时间，包括 年 月 日 时 分 秒 毫秒
> * 日志等级    有INFO WARNING ERROR DEBUG等
> * 代码模块    当前运行的模块Request ID    日志会记录连续不同的操作，为了便于区分和增加可读性，每个操作都被分配唯一的Request > * ID,便于查找
> * 日志内容    这是日志的主体，记录当前正在执行的操作和结果等重要信息
> * 源代码位置  日志代码的位置，包括方法名称，源代码文件的目录位置和行号。这一项不是所有日志都有

## 2 常用日志

### 2.1 用户登陆 Horizon 日志

默认日志为:/var/log/httpd/error_log 中

如修改过 httpd 配置，日志文件位置可能有变化，如[Horizon 配置 HTTPS](https://github.com/BillWang139967/openstack_install/wiki/horizon_https)
