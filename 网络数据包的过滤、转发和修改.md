Linux下有好几个网络数据控制工具，最知名也最强悍的当属iptables，这货是netfilter团队开发的基于netfilter核心框架的防火墙，允许通过用户态的程序控制操作系统内核的网络数据包的路由规则。

#### 有关iptables的几个基本概念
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

#### 一些系统配置文件

`/etc/sysctl.conf` - `sysctl -p`

`/proc/sys/net/ipv4/ip_forward`

`/etc/network/interface`

#### 有效时间
对iptables的更改操作只是暂时性有效的，重启之后会自动还原。为了能够保存自定义设置，提供了`iptables-save`和`iptables-restore`命令，用于生成iptables配置文件以及从文件加载iptables规则，这样就可以将命令添加到网络配置脚本：

`/etc/network/interface`

#### begin！
