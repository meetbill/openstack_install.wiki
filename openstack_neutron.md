## neutron

在网络这一块，OpenStack经历了由nova-network（早期）到Quantum（F版本）再到Neutron（H版本）的演进过程。

### 原理图

![Screenshot](https://github.com/BillWang139967/openstack_install/blob/master/doc/images/principle/neutron.png)

### neutron包含组件及功能介绍：

* neutron-server ：对外提供rest api，接收请求 并将请求分发到不同的 neutron-plugin 上。
* neutron-plugin ：处理 Neutron Server 发来的请求，维护 OpenStack 逻辑网络的状态， 并调用 Agent 处理请求。每个厂商基于Openstack开发了模拟自己硬件的软件，这个软件就是plugin。 在早期，每个厂商开发各自的plugin，功能也是各自实现，有大量的代码是重复的；另外，不同的厂商有不同的开发标准，导致程序的兼容性很差。针对这种情况neutron-plugin 被分为了两部分：Core-plugin 和 Service-plugin 。
    * Core-plugin ： Neutron中即为ML2（Modular Layer 2），负责管理L2的网络连接。ML2中主要包括network、subnet、port三类核心资源，对三类资源进行操作的REST API被neutron-server看作Core API，由Neutron原生支持。其中：
        * Network ： 代表一个隔离的二层网段，是为创建他的租户而保留的一个广播域。Subnet 和 Port 始终被分配给某个特定的network。 Network 的类型包括Flat、Vlan、VxLan、Gre等等
        * Subnet：代表一个IPv4/v6的CIDR地址池，以及与其相关的配置，如网关、DNS等等，该 Subnet 中的 VM 实例随后会自动继承该配置。Subnet 必须关联一个 Network。

        * Port：代表虚拟交换机上的一个虚拟交换端口。VM 的网卡连接 VIF 连接Port后，就会拥有 MAC 地址和 IP 地址，Port 的 IP 地址是从Subnet 地址池中分配的。

    * Service-plugin ： 即为除core-plugin以外其它的plugin，包括l3 router、firewall、loadbalancer、VPN、metering等等，主要实现L3-L7的网络服务。这些plugin要操作的资源比较丰富，对这些资源进行操作的REST API被neutron-server看作Extension API，需要厂家自行进行扩展。

* neutron-agent ： 处理 Plugin 的请求，负责在 network provider 上真正实现各种网络功能。和 plugin 是一一对应的关系，

Neutron，其实和其他的OpenStack组件差不多，他都是一个中间层，自己基本不干具体的活，通过插件的机制，调用第三方的组件来完成相关的功能。

## 继续深入

### Linux bridge 和OVS(openvswitch)

linuxbridge和OVS，可以干的活是支持不同的网络，目前这两种Driver，都可以实现下面几种网络功能。

* local
* flat
* vlan
* vxlan【self-service 网络】
* GRE (linux bridge 不支持）

那么这5种网络里，`local网络，主要是用于测试，GRE网络，目前社区已经基本处于维护`，大家基本也可以不考虑。所以大家只需要了解其中3种就可以。

OpenStack的网络里，可以有4种的网络流量

* 管理网络：消息队列和数据库访问的网络
* API网络：外部调用API
* External：连接外网（provider 网络）
* Guest：虚拟机互相通讯网络 （Tenant 网络）

4种网络里，`和Neutron有关的就是 External 和 Guest，即 Provider 网络和 Tenant 网络`

对于Provider 网络和Tenant 网络，技术实现基本都是一样的，区别仅仅在于

* Provider 网络，是有管理员创建，常用的网络是：Flat和Vlan。vxlan基本是没有使用的可能性。默认为【flat】
* Tenant 网络，是由用户自己创建，可以设置的选项就是 vlan，vxlan和flat，local主要是测试使用。默认为【vxlan】