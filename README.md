# Lab 2026-12-23 · Small Office VLAN / OSPF / NAT / ACL

Cisco Packet Tracer 小型办公室组网实验。原理自查 + 思科命令熟练度诊断：VLSM、VLAN/Trunk、单臂路由、DHCP、OSPF、NAT overload、扩展 ACL。

## 拓扑

```text
PC0 (销售, VLAN 10) ── SW1 Fa0/1
PC1 (技术, VLAN 20) ── SW1 Fa0/2
PC2 (访客, VLAN 30) ── SW1 Fa0/3
SW1 Gi0/1 ── Trunk ── R1 Gi0/0
R1 Gi0/1 (10.0.0.1/30) ── R2 Gi0/0 (10.0.0.2/30)
R2 Gi0/1 (203.0.113.1/29) ── Server (203.0.113.2/29, 网关 203.0.113.1)
```

## 子网划分（192.168.10.0/24，VLSM 从大到小）

| VLAN | 需求 | 网段 | 掩码 | 可用范围 | 网关（第一个可用） | 广播 |
|---|---|---|---|---|---|---|
| 10 销售 | 50 台 | 192.168.10.0/26 | 255.255.255.192 | .1–.62 | 192.168.10.1 | .63 |
| 20 技术 | 25 台 | 192.168.10.64/27 | 255.255.255.224 | .65–.94 | 192.168.10.65 | .95 |
| 30 访客 | 12 台 | 192.168.10.96/28 | 255.255.255.240 | .97–.110 | 192.168.10.97 | .111 |

> 踩过的坑：第一次把广播地址（.63/.95/.111）当成了网关、可用范围也写到了广播地址。记住：网段最后一个地址永远是广播，谁都不能占。

## 做了什么

1. **VLAN/Trunk**：SW1 建 VLAN 10/20/30，Fa0/1–3 分别 access 进对应 VLAN，Gi0/1 做 Trunk 只放行 10,20,30。
2. **单臂路由**：R1 Gi0/0 子接口 .10/.20/.30，先 `encapsulation dot1Q <VLAN>` 再配网关 IP（顺序反了会报错，这是本次第二个坑）。
3. **DHCP**：R1 三个地址池，网关/DNS（203.0.113.2）齐全，先 `ip dhcp excluded-address` 排除网关与保留段。
4. **OSPF area 0**：R1 宣告三个 VLAN 网段 + 10.0.0.0/30，R2 宣告 10.0.0.0/30 + 203.0.113.0/29；network 后跟反掩码。
5. **NAT overload**：子接口标 `ip nat inside`、Gi0/1 标 `ip nat outside`，ACL 1 放行 192.168.10.0/24，`ip nat inside source list 1 interface Gi0/1 overload`。
6. **扩展 ACL 100**：挂在 R1 Gi0/0.30 入方向，拒绝访客网段访问 VLAN 10/20，最后 `permit ip any any` 放行其余（否则默认 deny 会误杀外网与 DHCP）。

完整命令见 `configs/`，思科↔eNSP 对照见 `cisco-ensp-cheatsheet.md`。

## 验收结果（2026-12-23 实测）

- [x] 三台 PC 通过 DHCP 拿到正确网段地址、网关、DNS
- [x] PC0 能 ping 通 PC1
- [x] PC0、PC1、PC2 都能 ping 通 Server 203.0.113.2
- [x] PC2 ping 不通 PC0、PC1（ACL 生效）
- [x] R1/R2 OSPF 邻居 FULL，R2 路由表有三条 O 路由（三个 VLAN 网段）
- [x] R1 有 NAT 转换记录

## 结论

原理懂（VLSM 切分、OSPF、ACL 放置思路），卡点是思科命令熟练度——只记得 eNSP 语法。后续练法：每次实验用 eNSP 对照翻译思科命令，直到不用翻译。
