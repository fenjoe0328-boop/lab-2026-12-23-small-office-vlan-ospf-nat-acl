# 思科 ↔ eNSP 命令对照速查（友人A专用）

> 2026-12-23 网络实验时整理的。你原理懂、eNSP 命令熟，缺的是思科语法翻译。这张表只给模板，尖括号里的地址和网段自己填——填的过程就是复习。

## 1. VLAN / Trunk（交换机）

| 动作 | eNSP（华为） | 思科 IOS |
|---|---|---|
| 建 VLAN | `vlan batch 10 20 30` | `vlan 10` 然后 `name Sales`，逐个建 |
| 接口进 VLAN | `port link-type access` + `port default vlan 10` | `switchport mode access` + `switchport access vlan 10` |
| Trunk | `port link-type trunk` + `port trunk allow-pass vlan 10 20 30` | `switchport mode trunk` + `switchport trunk allowed vlan 10,20,30`（逗号连，别用空格） |
| 查看 | `display vlan` / `display port vlan` | `show vlan brief` / `show interfaces trunk` |

## 2. 单臂路由（路由器子接口）

思科顺序不能反：**先封装，后配 IP**。

```
interface gigabitEthernet0/0          <- 物理口只 no shutdown，不配 IP
 no shutdown
interface gigabitEthernet0/0.<VLAN号>
 encapsulation dot1Q <VLAN号>
 ip address <该VLAN网关> <掩码>
```

eNSP 对照：子接口下是 `dot1q termination vid <VLAN号>` + `arp broadcast enable`，再配 IP。

## 3. DHCP（路由器）

思路完全不同：eNSP 在接口下开 `dhcp select interface`；思科是**建地址池**，请求从哪个子接口进来就自动匹配哪个池，子接口上不用开开关。

```
ip dhcp excluded-address <网关> <保留段末尾>     <- 先排除，不能发的别发
ip dhcp pool <池名>
 network <网段> <掩码>
 default-router <网关>
 dns-server <DNS地址>
```

查看发出去的记录：`show ip dhcp binding`（eNSP：`display ip pool`）。

## 4. OSPF

两边结构其实一样，都是「进进程 → 进区域 → network 宣告」，思科把 area 写在每条 network 后面：

```
router ospf 1
 network <网段> <反掩码> area 0
```

eNSP 对照：`ospf 1` → `area 0` → `network <网段> <反掩码>`。

反掩码 = 255.255.255.255 减掩码。例：/26 掩码 255.255.255.192 → 反掩码 0.0.0.63；/30 → 0.0.0.3；/29 → 0.0.0.7。自己算一遍再填。

查看：`show ip ospf neighbor`（邻居到 FULL 才算成）、`show ip route ospf`。
eNSP 对照：`display ospf peer brief`、`display ip routing-table protocol ospf`。

## 5. NAT overload（PAT）

思科三步：先用 ACL 定义「谁可以被转换」，再绑到外网口，最后标 inside/outside。

```
access-list 1 permit <内网网段> <反掩码>          <- 每个内网段一条
interface gigabitEthernet0/0.<VLAN号>              <- 每个子接口都要标
 ip nat inside
interface <外网口>
 ip nat outside
ip nat inside source list 1 interface <外网口> overload
```

eNSP 对照：`acl 2000` 里 `rule permit source <网段> <反掩码>`，然后外网口下 `nat outbound 2000`。思科的 inside/outside 标记是 eNSP 没有的，漏标是思科 NAT 最常见的坑。

查看：`show ip nat translations`（eNSP：`display nat session`）。

## 6. 扩展 ACL

思科：先建名单，再挂到接口上并指明方向。**顺序就是匹配顺序，deny 写在 permit 前面，最后一条隐含 deny all，别忘了放行其余流量。**

```
ip access-list extended <名字>
 deny ip <源网段> <反掩码> <目的网段> <反掩码>
 permit ip any any
interface <挂的接口>
 ip access-group <名字> in        <- in/out 是相对这个接口的方向
```

eNSP 对照：`acl 3000` 里 `rule deny ip source ... destination ...`，接口下 `traffic-filter inbound acl 3000`。

挂之前想清楚两件事：挂在哪个接口、方向朝哪。挂错方向等于没挂，还可能误杀 DHCP——DHCP 请求是从 PC 方向进子接口的，ACL 若挂在子接口 in 方向且 deny 范围太宽，就会把拿地址的请求一起拦了。

## 7. 通用小毛病

- `show` 命令在特权模式敲；在配置模式里要加 `do`，如 `do show ip interface brief`。
- 网段最后一个地址是广播，谁都不能占，包括网关。可用范围 = 网段地址+1 到 广播地址-1。
- 接口红着先查 `no shutdown`，再查对端。
- 查接口状态：`show ip interface brief`（eNSP：`display ip interface brief`），up/up 才算通。
