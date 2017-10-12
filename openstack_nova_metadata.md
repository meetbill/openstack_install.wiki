## nova metadata

元数据可以分为实例元数据(instance metadata)和用户数据(instance user data)。
* Metadata 主要包括虚拟机自身的一些常用属性，如 hostname、网络配置信息、SSH 登陆秘钥等，主要的形式为键值对。(通过nova boot 命令的--meta参数)
* user data 主要包括一些命令、脚本等。

## 场景
### 将 ssh public key 添加到 instance
* (1) 在 `Project -> Compute -> Access & Security` 中创建 Key Pair。
* (2) 启动实例时，选择创建的 key pair 
* (3) instance 启动后，可以看到 public key 已经保存到 .ssh/authorized_keys 中了
