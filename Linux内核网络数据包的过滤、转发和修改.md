Linux下有好几个网络数据控制工具，最知名也最强悍的当属iptables，这货是netfilter团队开发的基于netfilter核心架构的防火墙一部分，允许通过用户态的程序控制操作系统内核的网络数据包的路由规则。（Linux防火墙主要包括两个部分：一部分为netfilter，是内核过滤的基础架构；一部分为iptables，是用户态程序，用来编辑具体的过滤规则提供给内核netfilter。）

iptables其实相当于操纵内核中`ip_tables`模块的接口，暴露给用户层。除了iptables，还有arptables和ebtables，分别过滤arp协议包和以太网帧。而iptables过滤ip数据报。这是netfilter提供的功能，netfilter将一些钩子函数（hook）关联到内核网络协议栈的网络层ip协议上，一旦有ip数据报经过，hook函数将拦截数据报并交由一系列函数处理，再决定该数据报的去留。而一系列Hooks的“挂载点”就是下面提到的**规则链（chain）**，下图展示了netfilter在网络层过滤ip数据报的简要流程：

```
                                                          
                                                     <上层协议栈>------->[OUTPUT]
                                                          |                |
                                                   {规则匹配 ACCEPT} {规则匹配 ACCEPT}                   
                                                          |                |       
                                                       [INPUT]             |
                                                          |                |          
                                                     目标ip为本地           |          
                                                          |                |          
以太网帧--[拆包]-->解析的ip数据报--[PREROUTING]-->{规则匹配 ACCEPT}            |    
                                                          |                |                 
                                                     目标ip非本地       [POSTROUTING]-->{规则匹配 ACCEPT}-->待发送的ip数据报-->数据链路层                
                                                          |                 |                 
                                                      [FORWARD]----->{匹配规则 ACCEPT}
```

#### iptables里面的几个基本概念
##### 表（table）
iptables的所有防火墙规则被保存在表中，默认有如下五个表：

+ filter：过滤功能
+ nat：地址转换
+ mangle：修改数据包头信息
+ raw：数据包跟踪
+ security

##### 规则链（chain）
就是上面图示`[]`中的节点。每个表里又包含不同的链，那些具体的规则被分门别类到这几个内置链里：

+ PREROUTING
+ INPUT
+ FORWARD
+ OUTPUT
+ POSTROUTING

filter表有`INPUT`,`FORWARD`,`OUTPUT`链  
nat表有`PREROUTING`,`INPUT`,`OUTPUT`,`POSTROUTING`链  
mangle表包含以上所有链  
raw表仅有`PREROUTING`和`OUTPUT`链  
security表和filter有同样的链

我们可以从上图得到链的处理优先级：刚刚解析的ip数据报将触发挂在**PREROUTING**上的hook函数，如果该节点的规则允许通过了，将检查报文头部的目标（dst），如果是本机，则触发**INPUT**上的hook函数，规则ACCEPT后，放行并进入上层协议栈处理；如果不是本机，则触发**FORWARD**上的hook函数，规则ACCEPT，就进入**POSTROUTING**链的处理阶段，流程相同，如果规则ACCEPT，就将这个ip数据报发往下一层协议栈重新封包。还有一个**OUTPUT**链，触发它上面hook函数的条件是发送本地产生的ip数据报，例如构造一个ip数据报发出去或来自上层的包经ip协议传到底层。然后，对于规则ACCEPT的包同样发往最终出口**POSTROUTING**阶段，和**FORWARD**阶段之后的处理流程一样。

对链的操作又分新建自定义链、删除自定义链以及修改，均可由参数配置。ex：`-N customchain`为新建一个自定义链。

##### 匹配规则/命令（rule/command）：
来自网络的数据进入内核首先会被拆包，分析，从而得到包的头部信息字段。而规则就是指定字段匹配的数据包要跳转（jump，这里指虚拟的跳转，意为进入“目标”进行处理）到目标（target）。一个例子：

```sh
# 这就是一条匹配规则，表示匹配[网络层协议是tcp，目标ip地址为192.168.1.3，目标端口为8888]的数据包
-p tcp -d 192.168.1.3 --dport 8888
```

iptables包含超多规则的设置参数，这里不再赘述，具体请查阅`man iptables`。

对链内规则的操作也分追加、删除、修改、插入等，同样在指定规则链处通过参数配置，ex：`-A INPUT`为INPUT链追加一条规则。

##### 目标（target）
目标就是指派数据包的最终发落，匹配的数据包该做什么：

+ ACCEPT
+ REJECT
+ DROP
+ SNAT
+ DNAT
+ MASQUERADE
+ LOG
+ INPUT
+ OUTPUT

完整示例: `iptables [-t filter] -A INPUT -p tcp -d 192.168.1.3 --dport 8888 -j REJECT`，`-j/--jump`后面指定的就是目标动作，有些目标动作后面还有可选项，以细化操作，如`-j DNAT --to 127.0.0.1:3000`。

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

#### 几个例子

```sh
# 通过限制单位时间内通过的packet数量来防止ddos攻击
iptables -A INPUT -m limit --limit 50/second --limit-burst 100 -j REJECT
iptables -A INPUT -m limit --limit 1000/minute --limit-burst 100 -j REJECT

# 单网卡做网络代理
iptables -t nat -A PREROUTING -p tcp -d ${proxy} --dport ${proxy_port} -j DNAT --to ${destination}:${port};
iptables -t nat -A POSTROUTING -p tcp -d ${destination} --dport ${port} -j SNAT --to ${proxy}:${proxy_port};
iptables -t nat -A POSTROUTING -p tcp -s ${destination} --sport ${port} -j SNAT --to ${proxy}:${proxy_port};

# 本机端口转发
iptables -t nat -A OUTPUT -p tcp --dport ${1} -j DNAT --to 127.0.0.1:${2}
iptables -t nat -A POSTROUTING -p tcp --dport ${1} -j DNAT --to 127.0.0.1:${2}

# 负载均衡
iptables -A PREROUTING -p tcp --dport ${1} -m state --state NEW -m nth --counter 0 --every ${2} --packet 0 -j DNAT --to-destination ${3}
```