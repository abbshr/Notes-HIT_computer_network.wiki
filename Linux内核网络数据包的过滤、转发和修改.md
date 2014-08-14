Linux下有好几个网络数据控制工具，最知名也最强悍的当属iptables，这货是netfilter团队开发的基于netfilter核心框架的防火墙，允许通过用户态的程序控制操作系统内核的网络数据包的路由规则。

#### iptables里面的几个基本概念
##### 表（table）：

+ filter
+ nat
+ mangle

##### 规则链（chain）：

+ PREROUTING
+ INPUT
+ FORWARD
+ OUTPUT
+ POSTROUTING

##### 规则/命令（rule/command）：



##### 目标（target）：

+ ACCEPT
+ REJECT
+ DROP
+ SNAT
+ DNAT
+ MASQUERADE
+ LOG
+ INPUT
+ OUTPUT

#### 相关的系统配置文件

+ `/etc/sysctl.conf`：系统内核的参数配置。使用`sysctl -p`让修改即时生效。
    这里可能修改`net.ipv4.ip_forward`字段，`1`为启用网络转发，`0`为禁止。  
    与之相关的是内存中的`/proc/sys/net/ipv4/ip_forward`文件。

+ `/etc/network/interfaces`：网络接口参数配置，配置详见`man interfaces`。

#### 有效时间
对iptables的更改操作只是暂时性有效的，重启之后会自动还原。为了能够保存自定义设置，提供了`iptables-save`和`iptables-restore`命令，用于生成iptables配置文件以及从文件加载iptables规则，这样就可以将以下命令添加到网卡配置文件`/etc/network/interfaces`：

```sh
# 网卡启动
pre-up iptables-restore < /etc/iptables.up.conf
post-up iptables-save > /etc/iptables.up.conf
# 网卡关闭
pre-down iptables-restore < /etc/iptables.down.conf
post-down iptables-save > /etc/iptables.down.conf
```

#### begin！
