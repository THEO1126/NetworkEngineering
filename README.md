# 网络笔记

本文档由 GitHub Actions 自动生成。


---

# 👉🏻网络配置命令

# 一、常用命令

## 交换机配置

```shell
display version  查看交换机软件版本
display clock    查看交换机时钟
display saved-configuration    显示系统保存配置
display current-configuration  显示系统当前配置
reset saved-configuration    恢复交换机出厂设置
reboot 重启
sysname sw1  设备重命名
undo info-center enable 关闭信息提示

```
## 接口管理

查看接口信息

```shell
interface gigabitethernet 0/0/1     进入指定的接口或子接口视图，进入0/0/1的接口
display interface               查看接口当前运行状态和接口统计信息
display interface brief         查看接口状态和配置的简要信息。
display interface description   查看指定接口的描述信息
display interface vlanif        查看VLANIF接口的状态信息、配置信息和统计信息。
```
接口配置
```shell
port                                               配置接口的缺省VLAN并加入该VLAN
port description                                   配置接口的描述信息，描述与接口相连的设备类型
port gigabitethernet 0/0/1 to 0/0/4
port default vlan                                  配置接口的缺省VLAN并同时加入这个VLAN。
port link-type {access | hybird | trunk}           配置接口的链路类型
port trunk allow-pass vlan {vlanid}                将trunk接口加入vlan
port default vlan {vlanid}

# 端口组
port-group group-member g0/0/1 to g0/0/4    创建临时端口组
port-group _port-group-name_   创建并进入永久端口组视图
group-member g0/0/1 to g0/0/4   进入端口组后，将接口添加到指定永久端口组中
undo group-member g0/0/1  将指定端口从端口组移除
undo port-group _port-group-name_ 删除端口组
```

## VLAN配置

**VLAN管理**
```shell
vlan {id}                      创建VLAN并进入VLAN视图，如果VLAN已存在，直接进入该VLAN的视图。
vlan batch 10 to 20            批量创建VLAN
vlan batch 20 23 25            创建多个vlan
vlan range 10 to 20            创建临时VLAN组，并进入VLAN-Range视图
vlan statistics                配置VLAN的流量统计模式，即配置按包或按字节进行VLAN流量统计。
vlan statistics interval       配置VLAN的流量统计的时间间隔
ip address                     用来配置接口的IP地址。 
```

**删除vlan**
```shell
删除vlan

[Huawei]int vlan 40                  进入该vlan视图
[Huawei-Vlanif40]undo ip address     删除绑定的ip地址
[Huawei]undo interface Vlanif 40     删除vlan
``` 

**VLAN查看**
```shell
display vlan                              显示VLAN信息
display vlan {pvid} verbose               查看vlan的详细信息
display port vlan                         查看VLAN中包含的接口信息
display sub-vlan                          查看Sub-VLAN类型的VLAN表项信息
display super-vlan                        查看Super-VLAN类型的VLAN表项信息
display mac-vlan mac-address all          查看所有MAC地址划分VLAN的配置信息
display mac-vlan vlan 2                   查看vlan 2 MAC地址划分VLAN的配置信息
```

## 路由

**查看路由**
```shell
display ip routing-table        显示路由信息
display ospf peer               查看ospf邻接等信息
display ospf peer brief         查看ospf邻接等简要信息
display rip                     查看rip路由信息
```

**静态路由**
```shell
<Huawei> system-view
# 查看IPv4路由表中当前激活路由的摘要信息
<Huawei> display ip routing-table
#ip route-static 目的ip  目标地址掩码  下一跳ip
[Huawei] ip route-static 10.0.1.0 255.255.255.0 10.0.0.1
#删除路由
[Huawei] undo ip route-static 10.0.1.0 255.255.255.0 10.0.0.1
```

## MAC地址
```shell
#查询MAC地址表
display mac-address
#查看交换机某个 vlan 对应的 mac-address
mac-address vlan 1
#查询指定 mac-address 相关信息
display mac-address 6C4B-909D-41F6
# 令查询IP地址与MAC地址的映射关系
display arp
# 清空arp条目
arp -a -d
```

## DHCP操作

```shell
<ac> system-view
#开启DHCP功能
[ac] dhcp enable
#进入vlan的接口视图
[ac] interface vlan 1
#设置vlan的三层网关路由
[ac-Vlanif1] ip address 192.168.10.1 255.255.255.0
#开启接口采用接口地址池的DHCP服务器功能。
[ac-Vlanif1] dhcp select interface
```

### DHCP地址池

**创建地址池范围**
```shell
#1、基于接口视图
[ac]interface vlan 1
# 指定的DHCP Server预分配给DHCP Client的IP地址范围。
## dhcp server ip-range start-ip-address end-ip-address
[ac-Vlanif1] dhcp server ip-range 192.168.10.100 192.168.10.120
# 指定DHCP Server预  分配给DHCP Client的IP地址的子网掩码
## dhcp server mask { mask | mask-length }
[ac-Vlanif1] dhcp server mask 255.255.255.0
```
**配置不参与自动分配的 IP 地址**
```shell
#1、基于接口视图
[ac]interface vlan 1
# 配置地址池中不参与自动分配的IP地址
## dhcp server excluded-ip-address start-ip-address [ end-ipaddress ]
[ac-Vlanif1]dhcp server excluded-ip-address 192.168.1.10
[ac-Vlanif1]dhcp server excluded-ip-address 192.168.10 230 192.168.10 240
```

### DHCP配置举例

在AC上配置VLANIF100接口为AP提供IP地址，配置VLANIF101接口为STA提供IP地址，并配置下一跳为Router的缺省路由
```shell
[AC] dhcp enable  
[AC] interface vlanif 100  
[AC-Vlanif100] ip address 10.23.100.1 24  
[AC-Vlanif100] dhcp select interface  
[AC-Vlanif100] quit  
[AC] interface vlanif 101  
[AC-Vlanif101] ip address 10.23.101.1 24  
[AC-Vlanif101] dhcp select interface  
[AC-Vlanif101] dhcp server excluded-ip-address 10.23.101.2  
[AC-Vlanif101] quit  
[AC] ip route-static 0.0.0.0 0.0.0.0 10.23.101.2
# DNS服务器地址
# 接口地址池场景，需要在VLANIF接口视图下执行命令
dhcp server dns-list ip-address  &<1-8>
#全局地址池场景，需要在IP地址池视图下执行命令
dns-list ip-address &<1-8>
```

## WLAN业务
[华为无线：AC+AP+交换机(ENSP实验) - 知乎](https://zhuanlan.zhihu.com/p/719934920)
### AP

**创建AP组（可选）**
```shell
[ac]wlan      # 进入wlan视图
# 创建AP组名 ap-group name group-name，缺省情况下，系统上存在名为default的AP组
[ac-wlan-view]ap-group name apGroup
[ac-wlan-view]display ap-group { all | name group-name } #查看AP组的信息     
```
**创建域管理模板**
在域管理模板下配置AC的国家码并在AP组下引用域管理模板
```shell
[AC-wlan-view] regulatory-domain-profile name default  
[AC-wlan-regulate-domain-default] country-code cn  
[AC-wlan-regulate-domain-default] quit  
[AC-wlan-view] ap-group name ap-group1  
[AC-wlan-ap-group-ap-group1] regulatory-domain-profile default
```

**配置AP上线（添加AP）**

>前提是先配置DHCP服务器，为AP分配IP地址

添加AP有三种方式：离线导入AP、自动发现AP以及手工确认未认证列表中的AP
- 自动发现AP：当配置AP的认证模式为不认证或配置AP的认证模式为MAC或SN认  
证且将AP加入AP白名单中，则当AP与AC连接时， AP将被AC自动发现并正常上  
线。

>首先配置AC方式为不认证，待AP上线后，再改成MAC认证，并指定的MAC地址到AP白名单

```shell
[ac]wlan
# 不认证
[ac-wlan-view]ap auth-mode no-auth
# 配置AP认证模式为 MAC认证或SN认证
[ac-wlan-view]ap auth-mode { mac-auth | sn-auth }
## 添加指定的MAC地址到AP白名单
[ac-wlan-view]ap whitelist mac ap-mac1
## 添加指定的SN到AP白名单
[ac-wlan-view]ap whitelist sn ap-sn1
# 方式、手动确认
[ac-wlan-view] display ap unauthorized record #查看未认证通过的AP信息
## 确认未认证通过的 AP，确认后， AP将进入“normal”状态。
[ac-wlan-view] ap-confirm { all | mac ap-mac | sn ap-sn }
```
**将AP放到指定的AP组（可选）**

```shell
[ac]wlan
# 可通过AP id后者mac进入ap视图，ap-id 0 或 ap-mac 00e0-fce7-6420
[ac-wlan-view]ap-id 0
# 将视图下的AP添加进名为ap-group1的AP组
[ac-wlan-ap-0]ap-group ap-group1
```

**capwap隧道配置源接口**
❗(重要）为capwap隧道配置源接口，否则AC上无法发现AP
```shell
# !!(重要）为capwap隧道配置源接口，否则AC上无法发现AP
[ac]capwap source interface Vlanif 10
# 开启CAPWAP DTLS不认证方式
## AC默认开启CAPWAP控制隧道的DTLS加密功能。开启该功能，添加AP时AP会上线失败，此时需要先开启CAPWAP DTLS不认证方式让AP上线，以便AP获取安全凭证AP上线后应及时关闭该功能，避免未授权AP上线。
[ac]capwap dtls no-auth enable
# AP上线后应及时关闭CAPWAP DTLS不认证方式
[ac]undo capwap dtls no-auth enable
```

**检查配置结果**
```shell
display ap global configuration #查看AP的认证模式 
display ap blacklist #查看AP黑名单信息
display ap whitelist { mac | sn } #查看AP白名单信息
display ap all #查看AP的上线结果
display ap unauthorized record #查看未认证通过的AP信息
ap-confirm { all | mac ap-mac | sn ap-sn } #确认未认证通过的AP，确认后，AP将进入normal状态
```

### SSID

创建名为“wlan-net ”的安全模版，配置安全策略
```shell
# 以配置WPA-WPA2+PSK+AES的安全策略为例，密码为THEO1126
[AC-wlan-view] security-profile name wlan-net  
[AC-wlan-sec-prof-wlan-net]security wpa-wpa2 psk pass-phrase THEO1126 aes
```
 创建名为“ wlan-net”的SSID模板，并配置SSID名称为“ wlan-net-wifi”
```shell
[AC-wlan-view] ssid-profile name wlan-net
[AC-wlan-ssid-prof-wlan-net] ssid wifi-name
```
创建名为“wlan-net”的VAP模板，配置业务数据转发模式、业务VLAN，并且引用安全模板和SSID模板
```shell
[AC-wlan-view] vap-profile name wlan-net 
# 数据转发模式 direct-forward：直接转发  tunnel：隧道转发  
[AC-wlan-vap-prof-wlan-net] forward-mode direct-forward
[AC-wlan-vap-prof-wlan-net] service-vlan vlan-id 101
[AC-wlan-vap-prof-wlan-net] security-profile wlan-net
[AC-wlan-vap-prof-wlan-net] ssid-profile wlan-net
[AC-wlan-vap-prof-wlan-net] quit
# 复制版
vap-profile name wlan-net 
forward-mode direct-forward
service-vlan vlan-id 101  # 改成对应id
security-profile wlan-net
ssid-profile wlan-net
```
配置AP组引用VAP模板， AP上射频0和射频1都使用VAP模板“ wlan-net”的配置
```shell
[AC-wlan-view] ap-group name ap-group1  
[AC-wlan-ap-group-ap-group1] vap-profile wlan-net wlan 1 radio 0  
[AC-wlan-ap-group-ap-group1] vap-profile wlan-net wlan 1 radio 1  
[AC-wlan-ap-group-ap-group1] quit
```
验证业务配置
```shell
# 查看SSID为wlan-net的配置信息
## WLAN业务配置会自动下发给AP，配置完成后，通过执行命令display vap ssid wlan-name查看如下信息，当“ Status”项显示为“ON”时，表示AP对应的射频上的VAP已创建成功
[AC]display vap ssid wlan-name
# 查看状态，查看终端设备接入到无线网络的情况
[AC]display station ssid wlan-name
```

# 二、知识点

## IP地址

**私有IP地址**

- A类地址范围：10.0.0.0到10.255.255.255
    
- B类地址范围：172.16.0.0到172.31.255.255
    
- C类地址范围：192.168.0.0到192.168.255.255

## 端口
### 端口链路类型

[华为---VLAN的 Access、Trunk、Hybrid端口对比解析及示例配置_port hybrid pvid vlan 10-CSDN博客](https://blog.csdn.net/lehe99/article/details/132119565)

#### Access链路类型

Access链路类型是最常见的以太网端口链路类型之一。在这种模式下，交换机的端口**用于连接单个设备，如计算机、服务器或打印机。** Access端口只传输所连接设备所在的VLAN中的数据包。这种模式通常用于小型网络中。

```shell
port link-type access     # 端口模式设为Access
port default vlan 10      # 将端口加入到VLAN 10
```

- **行为逻辑**：
    - ❗**接收方向**： 无论收到什么帧，都强制认为它属于 VLAN 10，并打上VLAN 10的标签。
    - ❗**发送方向**： 所有要从该端口发出的、属于VLAN 10的帧，**在发出前一定会被剥离VLAN标签**。它**永远不会**发送带标签的帧。


- **结果**： 连接在这个口上的终端设备完全感知不到VLAN的存在，它只收发普通的以太网帧（无标签帧）。

**适用场景**：**连接最终用户终端设备**，这些设备不需要也不理解VLAN标签。

 优点
- 简单：Access链路类型非常简单，只需将端口连接到设备上即可。
- 安全：Access链路类型只传输所连接设备所在的VLAN中的数据包，从而降低了网络攻击的风险。
缺点
- 不灵活：Access链路类型只允许传输一个VLAN的数据包，如果需要连接多个VLAN，则需要使用Trunk或Hybrid链路类型。

#### Trunk链路类型

Trunk链路类型是用于连接不同VLAN的以太网端口链路类型之一。在这种模式下，**交换机的端口用于连接多个VLAN，使它们可以互相通信。** Trunk端口可以同时传输多个VLAN的数据包。这种模式通常用于需要大量带宽和多个VLAN的网络中，如数据中心和企业网络。

**PVID的重要性**：
- 在Trunk口上，PVID决定了无标签帧的处理方式
- 如果PVID不在允许列表，无标签帧会被丢弃

❗**未设置PVID**
```shell
port link-type trunk
port trunk allow-pass vlan 10 20
# 没有设置trunk pvid，使用默认PVID（通常是VLAN 1）
```
1. **假设PVID默认是VLAN 1**：
    - 接收无标签帧 → 打上VLAN 1标签
    - 但是VLAN 1**不在允许列表中** → **帧被丢弃！**

2. **如果PVID=1且只允许VLAN 10**：
    - 这个端口**几乎无法工作**！
    - 因为它会丢弃所有无标签帧（标记为VLAN 1后被丢弃）
    - 只能接收VLAN 10的带标签帧


❗**PVID**
>Trunk端口的PVID只能**设置一个VLAN ID**
```shell
port link-type trunk
port trunk allow-pass vlan 10 20
trunk pvid vlan 10
```
1. **接收方向**：
    - 收到**无标签帧** → 打上VLAN 10标签（因为PVID=10）
    - 收到**VLAN 10或20带标签帧** → 正常接收
    - 收到**其他VLAN带标签帧** → 丢弃（只允许VLAN 10 20）
    
2. **发送方向**：
    - 发送**VLAN 10的帧** → 剥离标签，以无标签帧发送（因为是PVID）
    - 发送**其他VLAN的帧** → 带标签发送（VLAN 20）

 优点
- 节省物理端口：Trunk链路类型可以使用一条物理链路来传输多个VLAN的数据，这样可以节省物理端口和网络带宽。
- 灵活：Trunk链路类型允许管理员配置不同的VLAN之间的通信，从而使网络更加灵活。

 缺点
- 安全问题：由于Trunk端口可以传输多个VLAN的数据包，所以如果没有正确配置，可能会造成安全问题。

#### Hybrid链路类型

Hybrid链路类型是一种同时支持Access和Trunk功能的以太网端口链路类型。在这种模式下，**交换机的端口可以同时连接单个设备和多个VLAN，从而实现单个设备在不同VLAN之间通信的目的。** 这种模式通常用于需要连接多个VLAN，但同时需要单个设备可以访问不同的VLAN的网络中。

**allow-pass**命令的作用：
- **仅允许VLAN通过，不指定标签行为**
- 但Hybrid端口**必须**为每个VLAN指定`untagged`或`tagged`
- allow-pass 在Hybrid端口上是多余的

在华为/华三设备上，Hybrid端口的**每个VLAN必须明确指定标签行为**：
- `port hybrid untagged vlan X` → 允许VLAN X通过，且无标签发送
- `port hybrid tagged vlan X` → 允许VLAN X通过，且带标签发送
**关键点**：`untagged`和`tagged`命令本身就**隐含了"允许通过"**！

❗ Trunk端口和Hybrid端口的一个**核心区别**：**Trunk端口的PVID只能设置一个VLAN ID**

需要多个VLAN都以无标签方式发送时：
```shell
# 允许VLAN 10和20，都设置为无标签发送
port link-type hybrid
port hybrid pvid vlan 10        # 关键1：接收无标签帧标记为VLAN 10
port hybrid untagged vlan 10    # 关键2：发送VLAN 10帧时剥离标签（与PVID一致）
port hybrid tagged vlan 20      # 关键3：发送VLAN 20帧时保留标签
# 虽然Hybrid端口的PVID也只能设一个，但可以通过`untagged`命令让多个VLAN都以无标签方式发送
❗ #设置了pvid的VLAN，必须设置untagged或者tagged，否则该VLAN无法从该端口发送出去，因为不在端口的允许列表中
```

1. **接收方向**：
    - 无标签帧 → 标记为VLAN 10
    - VLAN 10带标签帧 → 正常接收
    - VLAN 20带标签帧 → 正常接收
    - 其他VLAN带标签帧 → 丢弃（未允许）

2. **发送方向**：
    - VLAN 10的帧 → 剥离标签发送
    - VLAN 20的帧 → 带VLAN 20标签发送

优点
- 灵活性：Hybrid链路类型可以同时满足Access和Trunk链路类型的需求，可以在单个端口上提供更多的灵活性和可配置性。
缺点
- 复杂性：与Access和Trunk链路类型相比，Hybrid链路类型的配置和管理较为复杂。需要管理员了解多个VLAN之间的通信关系，以确保网络安全。

![[端口类别.png]]

### 端口标识
#### PVID

**1、PVID的定义**
PVID（Port VLAN ID）即**端口默认VLAN ID**，它的作用是：
- 当端口收到**无标签帧**时，自动将其标记为该PVID
- 当发送属于PVID的帧时，会**剥离标签**发送

**2、Trunk端口的固定规则**
Trunk端口有一个固定的行为模式：
- **PVID对应的VLAN** → 发送时**无标签**（untagged）
- **其他所有VLAN** → 发送时**带标签**（tagged）
这个规则决定了Trunk端口**只能有一个VLAN是无标签的**，因此PVID只能是单个VLAN。


**3、Trunk与Hybrid在PVID方面的对比**

| 特性            | Trunk端口                                | Hybrid端口                 |
| ------------- | -------------------------------------- | ------------------------ |
| **PVID数量**    | **只能1个**                               | **只能1个**                 |
| **无标签VLAN数量** | **只能1个**（就是PVID）                       | **可以多个**（通过`untagged`配置） |
| **PVID作用**    | 1. 接收无标签帧→标记为PVID  <br>2. 发送PVID帧→剥离标签 | 同Trunk                   |
| **标签控制**      | 固定：PVID无标签，其他带标签                       | 灵活：可单独指定每个VLAN的标签行为      |
#### untagged 和 tagged

**只控制发送方向（出口）**，不控制接收方向！

- **有标签（Tagged）**：发送时，带上VLAN号
- **无标签（Untagged）**：发送时，剥离VLAN号

| 特性         | `untagged`             | `tagged`                         |
| ---------- | ---------------------- | -------------------------------- |
| **工作方向**   | **发送方向**               | **发送方向**                         |
| **发送时的标签** | **剥离标签**（无标签）          | **保留标签**（带标签）                    |
| **接收时的标签** | 不控制（允许带/无标签帧进入）        | 不控制（允许带/无标签帧进入）                  |
| **适用对端设备** | 不支持VLAN的设备（PC、打印机）     | 支持VLAN的设备（交换机、路由器）               |
| **数据帧示例**  | `[目标MAC][源MAC][数据]...` | `[目标MAC][源MAC][802.1Q标签][数据]...` |
| **标签位置**   | 无标签字段                  | 在源MAC后插入4字节标签                    |
| **目的**     | 让终端设备无需处理VLAN          | 让网络设备识别VLAN归属                    |
## 直连和旁挂区别

**一、定义：**

**旁挂：**
- 旁挂是指将**设备（如无线控制器AC）连接到网络中的某个节点旁边**，而不是直接串联在主通信路径上。在旁挂模式下，AP（接入点）的业务数据可以不经过AC而直接到达上层网络，AC主要负责对AP的管理功能，如配置管理和用户接入认证。管理流通过CAPWAP隧道传输，这样可以减轻AC的负担。 
![[Pasted image 20251223220759.png]]
**直连：**
- 直连是指**AP、AC与上层网络串联在一起，所有数据必须通过AC到达上层网络**。在这种模式下，AC同时承担数据转发和管理的功能，所有的业务流量都经过AC进行处理和转发，这样增加了AC的工作负担，对其性能要求较高。
![[Pasted image 20251223220854.png]]

**二、性能和负载**

旁挂模式：由于AP的数据可以直接到达上层网络，AC的负担相对较轻，性能要求可以宽松一些。适用于对网络性能要求不高的场合。 

直连模式：所有流量都经过AC，AC需要处理所有的管理和业务数据，因此对其性能要求较高，适合对网络一致性和安全性要求较高的环境。

**三、适用场景**

旁挂：适合需要灵活性和移动性的场合，如大型企业或校园网络，能够有效减轻AC的负担，适合流量较大的环境。 

直连：适合小型网络或对安全性要求高的场合，如金融机构、政府部门等，能够确保所有流量经过AC进行统一管理和安全策略实施。
## WLAN数据转发方式

[什么是WLAN数据转发方式 - 华为](https://support.huawei.com/enterprise/zh/doc/EDOC1100102759/483d8412)

WLAN网络中的数据包括控制报文（管理报文）和数据报文。控制报文是通过CAPWAP的控制隧道转发的，用户的数据报文分为隧道转发（又称为“集中转发”）方式、直接转发（又称为“本地转发”）方式和Soft-GRE转发方式。
### 直接转发
- 直接转发方式是指用户的数据报文到达AP后，**不经过CAPWAP**的隧道封装而直接转发到上层网络。
- 但对于由AC作为控制点，控制用户接入认证（例如， 802.1X认证等）时，需要在AC上集中管理用户的接入认证请求，所以对于用户发送的认证报文，仍然会通过CAPWAP隧道集中到AC转发

![[Pasted image 20251223221550.png]]

### 隧道转发
- 隧道转发方式是指用户的数据报文到达AP后，需要经过CAPWAP数据隧道封装后发送给AC，然后由AC再转发到上层网络。
![[Pasted image 20251223221442.png]]
### 对比

| 数据转发方式           | 优点                                          | 缺点                                                |
| ---------------- | ------------------------------------------- | ------------------------------------------------- |
| 隧道转发（集  <br>中转发） | AC集中转发数据报文，安全  <br>性好，方便集中管理和控制。            | 业务数据必须经过AC转发，报文  <br>转发效率比直接转发方式低， AC  <br>所受压力大。 |
| 直接转发（本  <br>地转发） | 数据报文不需要经过AC转  <br>发，报文转发效率高， AC所  <br>受压力小。 | 业务数据不便于集中管理和控制。                                   |

## 生成树协议

在以太网交换网中部署生成树协议后，如果网络中出现环路，生成树协议通过拓扑计算，可实现：  
● 消除环路：通过阻塞冗余链路消除网络中可能存在的网络通信环路。  
● 链路备份：当前活动的路径发生故障时，激活冗余备份链路，恢复网络连通性

| 生成树协  议 | 特点                                                                                                      | 应用场景                                                                   |
| ------- | ------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| STP     | ● 形成一棵无环路的树，解决广  <br>播风暴并实现冗余备份。  <br>● 收敛速度较慢。                                                         | 无需区分用户或业务流量，所有  <br>VLAN共享一棵生成树。                                       |
| RSTP    | ● 形成一棵无环路的树，解决广  <br>播风暴并实现冗余备份。  <br>● 收敛速度快。                                                          | 无需区分用户或业务流量，所有  <br>VLAN共享一棵生成树。                                       |
| MSTP    | ● 形成多棵无环路的树，解决广  <br>播风暴并实现冗余备份。  <br>● 收敛速度快。  <br>● 多棵生成树在VLAN间实现负载  <br>均衡，不同VLAN的流量按照不  <br>同的路径转发。 | 需要区分用户或业务流量，并实现  <br>负载分担。不同的VLAN通过不同  <br>的生成树转发流量，每棵生成树之  <br>间相互独立。 |

### STP

### RSTP

### MSTP



# 三、工具使用

## ENSP

[Windows10添加回环网卡_创建环回网卡-CSDN博客](https://blog.csdn.net/weixin_45650628/article/details/131058666?spm=1001.2014.3001.5501)

[eNSP AC WEB配置（史上最详细）_enspacweb配置-CSDN博客](https://blog.csdn.net/weixin_45650628/article/details/131145731)

---

# 👉🏻配置案例


## Vlan配置互通

[VLAN典型配置 - S300, S500, S2700, S3700, S5700, S6700, S7700, S7900, S9700系列交换机 典型配置案例（V200） - 华为](https://support.huawei.com/enterprise/zh/doc/EDOC1000069491/b699322c)

### 1、配置基于接口划分VLAN示例（接入层设备作为网关）

![[Vlan互通配置-三层交换机.jpg]]
❗**通过在三层交换机中，配置三层网关路由实现互通**

**三层交换机**
设置vlan的三层网关路由
```shell
# 创建VLAN，进入vlan视图，设置vlan的三层网关路由
[Huawei]vlan 10
[Huawei-vlan10]interface vlan 10
[Huawei-Vlanif10]ip address 192.168.10.1 255.255.255.0
[Huawei]vlan 20
[Huawei-vlan20]interface vlan 20
[Huawei-Vlanif20]ip address 192.168.20.1 255.255.255.0
[Huawei]vlan 100
[Huawei]interface vlan 100
[Huawei-Vlanif100]ip address 192.168.100.1 255.255.255.0
```
其他配置
```shell
# 进入接口，配置为trunk接口并加入vlan中
[Huawei]interface GigabitEthernet 0/0/1
[Huawei-GigabitEthernet0/0/1]port link-type trunk
[Huawei-GigabitEthernet0/0/1]port trunk allow-pass vlan 10

[Huawei]interface GigabitEthernet 0/0/2
[Huawei-GigabitEthernet0/0/2]port link-type trunk
[Huawei-GigabitEthernet0/0/2]port trunk allow-pass vlan 20

# 进入接口，配置为access接口并加入vlan中
[Huawei]port-group 2
[Huawei-port-group-2]group-member GigabitEthernet 0/0/3 to GigabitEthernet 0/0/4
[Huawei-port-group-2]port link-type access
[Huawei-port-group-2]port default vlan 100

# 进入接口，配置为trunk接口，并放行所有的vlan
[Huawei]interface GigabitEthernet 0/0/5
[Huawei-GigabitEthernet0/0/5]port link-type trunk
[Huawei-GigabitEthernet0/0/5]port trunk allow-pass vlan all
```

**二层交换机A**  
```shell
# 创建VLAN
[Huawei]vlan 10

# 进入接口，配置为access接口并加入vlan中
[Huawei]interface GigabitEthernet 0/0/1
[Huawei-GigabitEthernet0/0/1] port link-type access
[Huawei-GigabitEthernet0/0/1]port default vlan 10

# 进入接口，配置为access接口并加入vlan中
[Huawei]interface GigabitEthernet 0/0/2
[Huawei-GigabitEthernet0/0/2] port link-type access
[Huawei-GigabitEthernet0/0/2]port default vlan 10

# 进入接口，配置为trunk接口，并放行所有的vlan
[Huawei]interface GigabitEthernet 0/0/3
[Huawei-GigabitEthernet0/0/3]port link-type trunk
[Huawei-GigabitEthernet0/0/3]port trunk allow-pass vlan all
```

**二层交换机B**
```shell
# 创建VLAN
[Huawei]vlan 20

# 进入接口，配置为access接口并加入vlan中
[Huawei]interface GigabitEthernet 0/0/1
[Huawei-GigabitEthernet0/0/1] port link-type access
[Huawei-GigabitEthernet0/0/1]port default vlan 20

# 进入接口，配置为access接口并加入vlan中
[Huawei]interface GigabitEthernet 0/0/2
[Huawei-GigabitEthernet0/0/2] port link-type access
[Huawei-GigabitEthernet0/0/2]port default vlan 20

# 进入接口，配置为trunk接口，并放行所有的vlan
[Huawei]interface GigabitEthernet 0/0/3
[Huawei-GigabitEthernet0/0/3]port link-type trunk
[Huawei-GigabitEthernet0/0/3]port trunk allow-pass vlan all
```

## 静态路由

[静态路由典型配置 - S300, S500, S2700, S3700, S5700, S6700, S7700, S7900, S9700系列交换机 典型配置案例（V200） - 华为](https://support.huawei.com/enterprise/zh/doc/EDOC1000069491/743f6e24)

![[静态路由配置-二层交换机.png]]

❗**通过配置静态路由实现互通**
ip route-static {目的地址} {子网掩码} {下一跳}

**二层交换机**
```shell
#
interface Vlanif11
 ip address 192.168.11.2 255.255.255.252 
#
interface Vlanif12
 ip address 192.168.11.6 255.255.255.252 
#
interface Vlanif13
 ip address 192.168.11.10 255.255.255.252 
#
interface GigabitEthernet0/0/1
 port link-type trunk
 port trunk allow-pass vlan 11
#
interface GigabitEthernet0/0/2
 port link-type trunk
 port trunk allow-pass vlan 12
#
interface GigabitEthernet0/0/3
 port link-type trunk
 port trunk allow-pass vlan 13
#
ip route-static 192.168.10.0 255.255.255.0 192.168.11.1
ip route-static 192.168.20.0 255.255.255.0 192.168.11.5
ip route-static 192.168.30.0 255.255.255.0 192.168.11.9
```


**AC1**
```shell
#
interface Vlanif10
 ip address 192.168.10.1 255.255.255.0
 dhcp select interface
#
interface Vlanif11
 ip address 192.168.11.1 255.255.255.252
#
interface GigabitEthernet0/0/1
 port link-type trunk
 port trunk allow-pass vlan 10 11
#
interface GigabitEthernet0/0/2
 port link-type access
 port default vlan 10
#
interface GigabitEthernet0/0/3
 port link-type access
 port default vlan 10
#
interface GigabitEthernet0/0/4
 port link-type access
 port default vlan 10
#
ip route-static 0.0.0.0 0.0.0.0 192.168.11.2
```

**AC2**

```shell
#
interface Vlanif12
 ip address 192.168.11.5 255.255.255.252
#
interface Vlanif20
 ip address 192.168.20.1 255.255.255.0
 dhcp select interface
#
interface GigabitEthernet0/0/1
 port link-type trunk
 port trunk allow-pass vlan 12 20
#
interface GigabitEthernet0/0/2
 port link-type access
 port default vlan 20
#
interface GigabitEthernet0/0/3
 port link-type access
 port default vlan 20
#
interface GigabitEthernet0/0/4
 port link-type access
 port default vlan 20
#
ip route-static 0.0.0.0 0.0.0.0 192.168.11.6
```

**AC3**
```shell
#
interface Vlanif13
 ip address 192.168.11.9 255.255.255.252
#
interface Vlanif30
 ip address 192.168.30.1 255.255.255.0
 dhcp select interface
#
interface GigabitEthernet0/0/1
 port link-type trunk
 port trunk allow-pass vlan 13 30
#
interface GigabitEthernet0/0/2
 port link-type access
 port default vlan 30
#
interface GigabitEthernet0/0/3
 port link-type access
 port default vlan 30
#
interface GigabitEthernet0/0/4
 port link-type access
 port default vlan 30
#
ip route-static 0.0.0.0 0.0.0.0 192.168.11.10
```




