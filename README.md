# 分组数据网络综合设计：设计思路与复现指南

本项目使用 Cisco Packet Tracer，将 VLAN、单臂路由、静态路由、RIP、DHCP、两级 NAT/PAT、ACL、GRE 和应用服务组织到同一张网络中。设计包含 31 台路由器、32 台交换机、32 台 PC 和 2 台服务器，共 97 台设备。

整理者 · hqx

| 资料 | 入口 |
| --- | --- |
| Packet Tracer 工程 | [原版](工程文件/分组数据网络综合设计_原版.pkt) · [修改版](工程文件/分组数据网络综合设计_修改版.pkt) |
| 课程资料 | [综合设计与大纲](课件以及要求/综合设计/) · [基础实验 1～7](课件以及要求/基础实验/) |
| 实验记录 | [总体拓扑](assets/实验截图/00_分组数据网络总体拓扑.png) · [全部截图](assets/实验截图/) |

下载工程后用 Cisco Packet Tracer 打开。两份文件沿用原有版本标识，建议另存副本后再修改配置。

## 1. 从一次通信开始

先在 Packet Tracer 中搭建 [PC0 和 PC1 的接入网络](assets/实验截图/01_单臂路由局部拓扑.png)，让它们通过 R15 的两个子接口互通。再沿 PC0 到 Server0 的路径逐步加入汇聚路由和地址转换。每次修改后，在 Simulation 中分别跟踪请求与应答。

[课程任务与 16 组接线表](课件以及要求/README.md) · [实验截图索引](assets/编号对照表.csv) · [GRE 封装](assets/实验截图/51_GRE去程封装报文_Router1.webp)

截图按图 00～59 编号，记录不同阶段的配置和测试结果。FTP 复现实例统一使用 hqx，实际登录时以工程中的账户为准。

下图展示代表性路径。实线为物理路径的简化表示，虚线为 GRE 逻辑链路。各阶段的 NAT、ACL 和 DHCP 参数可能不同。

```mermaid
flowchart TB
  S[Server0 / Server1] --- R0 --- B[SW31]
  B --- R1 & R2
  R1 --- R3 & R4
  R2 --- R5 & R6
  R3 --- R7
  R7 --- R15 & R16
  R15 --- SW14
  SW14 --- PC0 & PC1
  R4 -. Tunnel19 .- R6
  R5 --- R11 --- R23 --- PC16
  R6 --- R14
  R14 --- R29 & R30
  R29 --- PC28 & PC29
  R30 --- PC30
```

## 2. 总体设计：先保证双向可达，再增加功能

网络分为用户接入、分级汇聚、骨干互联和服务器区。每两台 PC 共用一台末端交换机，但各自属于独立 VLAN 和子网；接入路由器通过一条 Trunk 上的两个子接口提供网关。

R0、R1、R2 通过 SW31 连接骨干；R0 通过 SW32 连接两台服务器。R3～R6、R7～R14 分级汇聚，R15～R30 接入用户。左侧使用静态路由，其余相关区域通过 RIP 学习远端网络。

建议按以下顺序实施，每一步验证通过再推进：

1. 确认接线、接口状态和地址规划。
2. 配置 VLAN、Trunk、子接口，验证本组跨 VLAN 通信。
3. 配置静态路由和 RIP，核对请求与应答的路径。
4. 配置各 VLAN 的 DHCP，核对实际租约和默认网关。
5. 配置两级 PAT，通过同一请求的报文和转换表验证。
6. 固定测试端点，逐次改变 ACL 接口方向。
7. 底层可达后建立 GRE，并配置走隧道的业务路由。
8. 最后验证 HTTP、FTP、Telnet。

## 3. 地址规划：让主机、VLAN、网关一一对应

VLAN 从 19 编号，骨干地址第三段与隧道编号也使用 19。对 PC 编号 `n`（0～31）：

| 项目 | 规则 |
| --- | --- |
| VLAN | `19 + n` |
| 用户网络 | `192.168.(19+n).0/24` |
| 默认网关 | `192.168.(19+n).254` |
| 规划主机地址 | `192.168.(19+n).1`，实际以 DHCP 租约为准 |
| 接入路由器 | `R(15 + floor(n/2))` |
| 末端交换机 | `SW(14 + floor(n/2))` |

例如 PC16 属于 VLAN35，网段为 `192.168.35.0/24`，网关为 `192.168.35.254`，由 R23/SW22 接入。

| 网络位置 | 网段或地址 |
| --- | --- |
| 服务器区 | `174.4.0.0/16`，网关 `174.4.19.254` |
| 骨干 | `174.3.0.0/16`；R1、R2、R0 为 `174.3.19.1/.2/.3` |
| 左侧汇聚 | `174.0.0.0/16` |
| 中左汇聚 | `174.1.0.0/16` |
| 右侧汇聚 | `174.2.0.0/16` |
| 下层互联 | `192.168.201.0/24`～`192.168.203.0/24` |
| 左侧转换区 | `202.0.19.0/24`；R15、R16、R7 为 `.1/.2/.3` |
| 其他接入链路 | `192.168.100.0/24`～`192.168.106.0/24` |
| GRE 隧道 | `10.0.0.0/30`，R4/R6 为 `.1/.2` |

上述为课程仿真的既定地址规划。

## 4. VLAN 与单臂路由：二层隔离，三层转发

以 PC0、PC1 为样例，在 SW14 上把 Fa0/1、Fa0/2 分别加入 VLAN19、VLAN20，Fa0/3 配为 Trunk。R15 的 Fa0/0 连接 Trunk，两个子接口分别作为网关。

以下为按报告参数编写的配置示例，不是从 `.pkt` 导出的完整运行配置：

```text
! SW14
vlan 19
vlan 20
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 19
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
interface FastEthernet0/3
 switchport mode trunk

! R15
interface FastEthernet0/0
 no shutdown
interface FastEthernet0/0.19
 encapsulation dot1Q 19
 ip address 192.168.19.254 255.255.255.0
interface FastEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.254 255.255.255.0
```

PC0 访问 PC1 时，先把帧交给自己的网关。SW14 在 Trunk 上添加 VLAN19 标签，R15 查路由后从 VLAN20 子接口发出，SW14 再去除标签交给 PC1。

用 `show vlan brief`、`show interfaces trunk` 和 `show ip interface brief` 分别检查成员、Trunk 和网关状态，然后双向 ping。对应图 01～05。

## 5. 路由：每一跳都要知道下一步往哪里走

静态区的下一跳应是本机可达的相邻路由器。例如 R15 到 R16 的用户网络经 `202.0.19.2`，到服务器区经 R7 的 `202.0.19.3`：

```text
ip route 192.168.21.0 255.255.255.0 202.0.19.2
ip route 192.168.22.0 255.255.255.0 202.0.19.2
ip route 174.4.0.0 255.255.0.0 202.0.19.3
```

这些只是 R15 的部分路由；汇聚节点和回程仍需完整配置。报告中服务器到 PC0 的回复依次经过 R0 → R1 → R3 → R7 → R15。

动态区以 R23 为例，在 RIP 中声明 `192.168.35.0`、`192.168.36.0`、`192.168.103.0`。在 `show ip route` 中确认远端路由实际出现，而不只看配置面板是否填入了网络。报告未明确记录 RIP 版本，复现时应检查设备现有配置及掩码处理。

报告中 PC16 → PC30 的去程为 R23 → R11 → R5 → R6 → R14 → R30；R23 学到的远端路由为 `[120/5]`，分别表示管理距离和跳数。对应图 06～19。

## 6. DHCP：一个用户子网对应一个地址池

在接入路由器上为每个 VLAN 建池，把对应子接口地址作为默认网关，并排除网关地址。以 R19 为例：

```text
ip dhcp excluded-address 192.168.27.254
ip dhcp excluded-address 192.168.28.254
ip dhcp pool hqx27
 network 192.168.27.0 255.255.255.0
 default-router 192.168.27.254
ip dhcp pool hqx28
 network 192.168.28.0 255.255.255.0
 default-router 192.168.28.254
```

PC8、PC9 选择 DHCP 后，分别核对 IP、掩码、网关，再与 `show ip dhcp binding` 对照。在 Simulation 筛选 DHCP，检查 Discover、Offer、Request、ACK；同一个报文在多个设备上会产生多行事件。UDP 67 → 68 只能说明是服务端发往客户端，Offer 与 ACK 还要检查消息类型。对应图 20～25。

## 7. 两级 PAT：沿途跟踪同一条会话

PC0/PC1 的流量先经 R15，再经 R7；PC2/PC3 由 R16 转发到 R7，只经过外层转换。PC0 的地址变化为：

```text
PC0                  R15 第一级             R7 第二级
192.168.19.1    →     202.0.19.1      →      174.0.19.1
```

报告初期使用多条静态映射共享同一外部地址，后续改为 PAT。复现 PAT 时先检查并按实际配置移除冲突的旧静态映射，再设置 inside/outside 和匹配规则。

```text
! R15 的相关配置
access-list 10 permit 192.168.19.0 0.0.0.255
access-list 10 permit 192.168.20.0 0.0.0.255
interface FastEthernet0/0.19
 ip nat inside
interface FastEthernet0/0.20
 ip nat inside
interface FastEthernet0/1
 ip nat outside
ip nat inside source list 10 interface FastEthernet0/1 overload

! R7 的源地址匹配，方向需结合其实际接口核对
access-list 10 permit host 202.0.19.1
access-list 10 permit 192.168.21.0 0.0.0.255
access-list 10 permit 192.168.22.0 0.0.0.255
ip nat inside source list 10 interface FastEthernet0/1 overload
```

从内部重新发起通信后，立即查看两台设备的 `show ip nat translations`。图 36 的同一 ICMP 会话为 `192.168.19.1:4 → 202.0.19.1:1024 → 174.0.19.1:1024`；这里冒号后是 ICMP 查询标识符。两表中间项一致，才能把两级转换对应起来。

不要仅凭外部访问失败就断言 NAT 阻止了所有入站访问：报告中的 PC2 → PC0 还受到 R16 缺少目标私网路由的影响。对应图 26～36。

## 8. ACL：规则之外还要判断接口和方向

R14 的 Fa0/0 面向 R29/R30，Fa0/1 面向 R6。标准 ACL `hqx` 拒绝源网段 `192.168.47.0/24`、`192.168.48.0/24`，并允许其他来源：

```text
ip access-list standard hqx
 deny 192.168.47.0 0.0.0.255
 deny 192.168.48.0 0.0.0.255
 permit any
```

固定 PC28/PC29 → R6，每次只在一个位置绑定 ACL：

| R14 绑定位置 | 报告结果 | 原因 |
| --- | --- | --- |
| Fa0/0 in | 失败 | 请求进入时源地址命中拒绝 |
| Fa0/0 out | 成功 | 回应源地址为 R6 |
| Fa0/1 in | 成功 | 回应源地址不在拒绝范围 |
| Fa0/1 out | 失败 | 请求离开时源地址命中拒绝 |

切换前使用 `no ip access-group hqx in` 或 `out` 解除上一处绑定，再到目标接口设置 `ip access-group hqx in/out`。用 `show ip interface` 与 `show access-lists` 核对当前状态及规则计数。permit 行计数不能当成拒绝次数。对应图 37～43。

## 9. GRE：先有底层路径，再建立逻辑链路

隧道外层端点为 R4 的 `174.1.19.2` 与 R6 的 `174.2.19.2`，内层接口为 `10.0.0.1/30`、`10.0.0.2/30`。先确认外层地址通过骨干独立可达，再配置：

```text
! R4
interface Tunnel19
 ip address 10.0.0.1 255.255.255.252
 tunnel source FastEthernet0/1
 tunnel destination 174.2.19.2
 tunnel mode gre ip
ip route 192.168.203.0 255.255.255.0 10.0.0.2

! R6
interface Tunnel19
 ip address 10.0.0.2 255.255.255.252
 tunnel source FastEthernet0/1
 tunnel destination 174.1.19.2
 tunnel mode gre ip
ip route 192.168.201.0 255.255.255.0 10.0.0.1
```

验证分三层：`show interfaces tunnel 19` 检查 up/up；路由表检查业务下一跳是否指向隧道对端；Simulation 检查外层 IP、GRE、内层 IP。外层 IP 协议号为 47，GRE Protocol Type 为 `0x0800`。

图 52 的实际路径为 R4 → SW0 → R1 → SW31 → R2 → SW1 → R6。路径跟踪中一个逻辑跳不代表底层没有中间路由器。GRE 本实验只提供封装，没有配置加密。对应图 44～52。

## 10. 应用服务：验证实际业务结果

| 服务 | 操作 | 报告证据 |
| --- | --- | --- |
| HTTP | Server0 编辑并保存首页，PC0 浏览 `http://174.4.0.1` | 返回自定义标题与正文，图 53～54 |
| FTP | Server1 开启服务、为 `hqx` 配置读写权限，上传后由 PC1 下载 `test.txt` | 上传、下载均为 95 字节，账户示例为 hqx |
| Telnet | R0 配置 VTY 口令、`login`、`transport input telnet`，PC2 连接 `174.3.19.3` | 显示 `Router>`，图 59 |

FTP 复现时先用 `ftp 174.4.0.2` 登录，输入用户名 `hqx`，用 `put test.txt` 上传。在 PC1 上重新登录，执行 `dir`、`get test.txt`、`quit`，最后用本地 `dir` 核对文件大小。

口令自行设置，不在 README 中提供。进入 `Router>` 只证明登录用户 EXEC，不能说明已经进入特权模式。FTP 的同名、同大小也不能替代逐字节内容核对。

服务器地址存在阶段差异：应用测试使用 Server0=`174.4.0.1`、Server1=`174.4.0.2`；PAT 复测中 Server0 曾通过 DHCP 获得 `174.4.0.2`。复现前先查看当前两台服务器地址，避免把不同阶段的地址同时使用。

## 11. 排错与验收

按一次通信的去程、回程分别检查：主机参数 → VLAN/Trunk → 网关 → 各跳路由 → ACL → NAT → 目的服务 → 回程网关与路由。

| 现象 | 优先检查 |
| --- | --- |
| 同 VLAN 可达、跨 VLAN 失败 | Trunk、802.1Q 标签、子接口与默认网关 |
| 获得地址但跨网段失败 | DHCP 实际下发的掩码和网关 |
| 服务器收到请求却无回复 | 服务器默认网关和 ARP 下一跳解析 |
| NAT 表为空 | 内部是否发起新流量、ACL 匹配、inside/outside、路由 |
| 改 ACL 后表现异常 | 旧绑定是否解除、方向是否以本路由器为参照 |
| Tunnel up 但业务不通 | 底层端点路由、业务静态路由和反向路径 |
| 首个 ping 超时、后续成功 | 对同一目标连续测试，并观察 ARP |

报告的典型验收包括 PC0↔PC1、PC16↔PC30、PC8/PC9 租约、两级 PAT、四种 ACL 方向、GRE 封装及三项应用服务。现有证据未遍历全部节点组合，也未验证并发容量、真实吞吐量或故障切换。

本文根据报告整理，未在 Packet Tracer 中重新运行所有实验。最终状态应以打开的项目配置与实际复测为准。
