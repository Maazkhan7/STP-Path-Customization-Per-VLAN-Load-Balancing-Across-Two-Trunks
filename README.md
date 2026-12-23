<div align="center">

# 🛣️ STP Path Customization — Per-VLAN Load Balancing Across Two Trunks

### Cisco Packet Tracer · Switching Series · PVST+, `spanning-tree vlan cost` and Trunk Forwarding

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Protocol](https://img.shields.io/badge/Protocol-PVST%2B-orange?style=for-the-badge)
![VLANs](https://img.shields.io/badge/VLANs-10%20%26%2020-blueviolet?style=for-the-badge)
![Trunking](https://img.shields.io/badge/Trunk-802.1Q-success?style=for-the-badge)
![Feature](https://img.shields.io/badge/Feature-Load%20Sharing-yellow?style=for-the-badge)
![Switches](https://img.shields.io/badge/Switches-2%20x%20Catalyst%203560--24PS-informational?style=for-the-badge)
![Status](https://img.shields.io/badge/Lab-Completed%20%E2%9C%85-brightgreen?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-CCNA%20%2F%20CCNP%20SWITCH-darkred?style=for-the-badge)

**Two trunks between two switches, but only one carries traffic. Why?**
STP blocks the second link for every VLAN. This lab changes STP's decision **per VLAN**, so VLANs 1 and 10 use one trunk and VLAN 20 uses the other.

</div>

---

## 📑 Table of Contents

1. [Lab Objective](#-lab-objective)
2. [Topology](#-topology)
3. [Base Configuration](#-base-configuration)
4. [Verification Stage by Stage](#-verification-stage-by-stage)
5. [Before vs After](#-before-vs-after)
6. [Why It Works](#-why-it-works)
7. [Global Cost vs Per-VLAN Cost](#-global-cost-vs-per-vlan-cost)
8. [Commands Reference](#-commands-reference)
9. [Key Takeaways](#-key-takeaways)
10. [Next Labs](#-next-labs)
11. [Author](#-author)

---

## 🎯 Lab Objective

| # | Question | Evidence |
|---|----------|----------|
| 1 | Are both trunks active? | `show interfaces trunk` on S-1 and S-2 |
| 2 | Which switch is the root, and which S-2 port is blocked? | `show spanning-tree` for VLANs 1, 10, 20 |
| 3 | Can VLAN 20 be moved to the blocked link without touching the other VLANs? | `spanning-tree vlan 20 cost 18` on S-2 Fa0/24 |
| 4 | Are both trunks now carrying traffic? | `show interfaces trunk` after the change |

---

## 🗺️ Topology

```text
   VLAN 10 ┌──────────┐          ┌──────────┐ VLAN 20
           │   PC0    │          │   PC1    │
           │ 10.1.1.1 │          │ 20.1.1.1 │
           └────┬─────┘          └─────┬────┘
              Fa0/1                  Fa0/11
                 └───────┐    ┌───────┘
                    ┌────┴────┴────┐
                    │     S-1      │  👑 ROOT for VLANs 1, 10, 20
                    │ 32769+0001.C7B0.CE48
                    └──┬────────┬──┘
                   Fa0/23    Fa0/24
                     ║          ║     ← two 802.1Q trunks
                   Fa0/23    Fa0/24
                    ┌──┴────────┴──┐
                    │     S-2      │
                    │ 32769+00D0.D3D6.5840
                    └────┬────┬────┘
                      Fa0/1  Fa0/11
                 ┌───────┘    └───────┐
           ┌─────┴────┐          ┌────┴─────┐
   VLAN 10 │   PC2    │          │   PC3    │ VLAN 20
           │ 10.1.1.2 │          │ 20.1.1.2 │
           └──────────┘          └──────────┘
```

![Topology](images/topology.png)

(the labeled topology shows F0/23 and F0/24 on both switches, with the configuration beside each switch)

| Device | Model | Bridge MAC | Role |
|--------|-------|------------|------|
| **S-1** | Catalyst 3560-24PS | `0001.C7B0.CE48` | Root bridge (lowest MAC) |
| **S-2** | Catalyst 3560-24PS | `00D0.D3D6.5840` | Non-root |

| Host | VLAN | IP | Connected To |
|------|:----:|----|--------------|
| PC0 | 10 (HR) | 10.1.1.1 | S-1 Fa0/1 |
| PC1 | 20 (Sales) | 20.1.1.1 | S-1 Fa0/11 |
| PC2 | 10 (HR) | 10.1.1.2 | S-2 Fa0/1 |
| PC3 | 20 (Sales) | 20.1.1.2 | S-2 Fa0/11 |

---

## ⚙️ Base Configuration

### S-1

```bash
s-1(config)# interface range fastEthernet 0/23-24
s-1(config-if-range)# switchport trunk encapsulation dot1q
s-1(config-if-range)# switchport mode trunk
s-1(config-if-range)# switchport trunk allowed vlan all

s-1(config)# vtp domain cisco
s-1(config)# vtp version 2

s-1(config)# vlan 10
s-1(config-vlan)# name HR
s-1(config)# vlan 20
s-1(config-vlan)# name sales

s-1(config)# interface fastEthernet 0/1
s-1(config-if)# switchport mode access
s-1(config-if)# switchport access vlan 10

s-1(config)# interface fastEthernet 0/11
s-1(config-if)# switchport mode access
s-1(config-if)# switchport access vlan 20
```

### S-2

```bash
S-2(config)# interface range fastEthernet 0/23-24
S-2(config-if-range)# switchport trunk encapsulation dot1q
S-2(config-if-range)# switchport mode trunk
S-2(config-if-range)# switchport trunk allowed vlan all

S-2(config)# vtp domain cisco

S-2(config)# interface fastEthernet 0/1
S-2(config-if)# switchport mode access
S-2(config-if)# switchport access vlan 10

S-2(config)# interface fastEthernet 0/11
S-2(config-if)# switchport mode access
S-2(config-if)# switchport access vlan 20
```

> VLANs 10 and 20 are created only on S-1. They reach S-2 through the shared VTP domain `cisco` (verified in [Stage 0](#-stage-0--vtp-and-vlan-database-sync)).

---

## 🔍 Verification Stage by Stage

### ✅ Stage 0 — VTP and VLAN Database Sync

Before testing STP, confirm that both switches share the same VLAN database.

```text
s-1# show vtp status                          S-2# show vtp status
VTP Version capable    : 1 to 2               VTP Version capable    : 1 to 2
VTP version running    : 2                    VTP version running    : 2
VTP Domain Name        : cisco                VTP Domain Name        : cisco
VTP Pruning Mode       : Disabled             VTP Pruning Mode       : Disabled
VTP Operating Mode     : Server               VTP Operating Mode     : Server
Number of existing VLANs : 7                  Number of existing VLANs : 7
Configuration Revision : 5                    Configuration Revision : 5
MD5 digest : 0xD8 0xA8 0x4B 0xBC ...          MD5 digest : 0xD8 0xA8 0x4B 0xBC ...
             0xD2 0x60 0x21 0x35 ...                       0xD2 0x60 0x21 0x35 ...
```

**🔎 Analysis**

| Check | S-1 | S-2 | Meaning |
|-------|:---:|:---:|---------|
| Domain name | cisco | cisco | Same VTP domain |
| Version running | 2 | 2 | S-2 runs v2 even though `vtp version 2` was only typed on S-1, so the version followed the domain |
| Configuration revision | 5 | 5 | Same revision, S-2 received S-1's changes |
| Number of VLANs | 7 | 7 | Same VLAN count (1, 10, 20 + the 4 default VLANs 1002-1005) |
| MD5 digest | identical | identical | **The two VLAN databases are the same** |

- ✅ VLANs 10 (HR) and 20 (sales) were created only on S-1 and reached S-2 through VTP.
- ℹ️ Both switches are in **Server** mode, which is fine for a lab. In production, switches are usually set to **client** or **transparent** mode to avoid an accidental overwrite of the VLAN database by a higher revision number.

![Stage 0a](images/00-s1-vtp-status.png)

![Stage 0b](images/00-s2-vtp-status.png)

---

### ✅ Stage 1 — Trunks on S-1 and S-2 (Before the Change)

```text
S-1# show interfaces trunk
Port        Mode         Encapsulation  Status        Native vlan
Fa0/23      on           802.1q         trunking      1
Fa0/24      on           802.1q         trunking      1

Port        Vlans allowed on trunk
Fa0/23      1-1005
Fa0/24      1-1005

Port        Vlans allowed and active in management domain
Fa0/23      1,10,20
Fa0/24      1,10,20

Port        Vlans in spanning tree forwarding state and not pruned
Fa0/23      1,10,20
Fa0/24      1,10,20                           <-- ✅ S-1 forwards on both
```

```text
S-2# show interfaces trunk
Port        Vlans in spanning tree forwarding state and not pruned
Fa0/23      1,10,20                           <-- ✅ all traffic uses this link
Fa0/24      none                              <-- ⚠️ blocked for every VLAN
```

**🔎 Analysis**

| Observation | Meaning |
|-------------|---------|
| Both ports are `trunking` with 802.1Q on both switches | The trunks are correctly configured |
| VLANs 1, 10, 20 are active | VTP and VLAN creation worked |
| S-2 Fa0/24 forwards **none** | STP blocks that link for **all** VLANs, so one 100 Mbps link sits idle |

![Stage 1a](images/01-s1-trunk.png)

![Stage 1b](images/02-s2-trunk-before.png)

---

### ✅ Stage 2 — S-1 Is the Root for Every VLAN

```text
S-1# show spanning-tree
VLAN0001
  Root ID    Priority    32769
             Address     0001.C7B0.CE48
             This bridge is the root
Interface        Role Sts Cost      Prio.Nbr Type
Fa0/23           Desg FWD 19        128.23   P2p
Fa0/24           Desg FWD 19        128.24   P2p

VLAN0010
  Root ID    Priority    32778
             Address     0001.C7B0.CE48
             This bridge is the root
Interface        Role Sts Cost      Prio.Nbr Type
Fa0/1            Desg FWD 19        128.1    P2p
Fa0/23           Desg FWD 19        128.23   P2p
Fa0/24           Desg FWD 19        128.24   P2p

VLAN0020
  Root ID    Priority    32788
             Address     0001.C7B0.CE48
             This bridge is the root
Interface        Role Sts Cost      Prio.Nbr Type
Fa0/23           Desg FWD 19        128.23   P2p
Fa0/24           Desg FWD 19        128.24   P2p
Fa0/11           Desg FWD 19        128.11   P2p
```

**🔎 Analysis**

| VLAN | Bridge Priority | = Base + VLAN ID |
|:----:|:---------------:|:----------------:|
| 1 | 32769 | 32768 + 1 |
| 10 | 32778 | 32768 + 10 |
| 20 | 32788 | 32768 + 20 |

- 👑 S-1 is the **root bridge in every VLAN** because it has the lowest MAC (`0001.C7B0.CE48`) with equal priorities.
- 🟢 Every port on the root is **Designated / Forwarding**.
- 🧩 The extra number in the priority is the **extended system ID** (the VLAN ID). PVST+ runs **one STP instance per VLAN**.

![Stage 2a](images/03-s1-vlan1-10.png)

![Stage 2b](images/04-s1-vlan20.png)

---

### ✅ Stage 3 — S-2 Baseline (Before the Change)

```text
S-2# show spanning-tree
VLAN0001
  Root ID    Priority    32769
             Address     0001.C7B0.CE48
             Cost        19
             Port        23 (FastEthernet0/23)
  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     00D0.D3D6.5840
Interface        Role Sts Cost      Prio.Nbr Type
Fa0/24           Altn BLK 19        128.24   P2p
Fa0/23           Root FWD 19        128.23   P2p

VLAN0010
  Root ID    Priority    32778
             Address     0001.C7B0.CE48
             Cost        19
             Port        23 (FastEthernet0/23)
Interface        Role Sts Cost      Prio.Nbr Type
Fa0/1            Desg FWD 19        128.1    P2p
Fa0/24           Altn BLK 19        128.24   P2p
Fa0/23           Root FWD 19        128.23   P2p

VLAN0020
  Root ID    Priority    32788
             Address     0001.C7B0.CE48
             Cost        19
             Port        23 (FastEthernet0/23)
Interface        Role Sts Cost      Prio.Nbr Type
Fa0/11           Desg FWD 19        128.11   P2p
Fa0/24           Altn BLK 19        128.24   P2p       <-- 🔴 VLAN 20 blocked here
Fa0/23           Root FWD 19        128.23   P2p       <-- ✅ VLAN 20 uses this link
```

**🔎 Analysis**

- For **all three VLANs**: Fa0/23 = Root / FWD, Fa0/24 = Alternate / BLK.
- Both links cost 19, so the tie is broken by the **sender port ID**. The root's Fa0/23 (`128.23`) is lower than Fa0/24 (`128.24`), so Fa0/23 wins in every VLAN.
- Result: **no load sharing**. One trunk carries everything, the other is a pure backup.

![Stage 3a](images/05-s2-vlan1-10-before.png)

![Stage 3b](images/06-s2-vlan20-before.png)

---

### ✅ Stage 4 — The Customization: VLAN 20 Cost on S-2 Fa0/24

```text
S-2# configure terminal
S-2(config)# interface fastEthernet 0/24
S-2(config-if)# spanning-tree ?
  bpdufilter   Don't send or receive BPDUs on this interface
  bpduguard    Don't accept BPDUs on this interface
  cost         Change an interface's spanning tree port path cost
  guard        Change an interface's spanning tree guard mode
  link-type    Specify a link type for spanning tree protocol use
  portfast     Enable an interface to move directly to forwarding on link up
  vlan         VLAN Switch Spanning Tree
S-2(config-if)# spanning-tree vlan 20 ?
  cost           Change an interface's spanning tree port path cost
  port-priority  Change an interface's spanning tree port priority
S-2(config-if)# spanning-tree vlan 20 cost 18
S-2(config-if)# do wr
Building configuration...
[OK]
```

**🔎 Analysis**

- 🎯 The key command is **`spanning-tree vlan 20 cost 18`**. It changes the cost **only in VLAN 20**.
- Cost is set on **S-2** (the non-root switch), on the port that **receives** the root's BPDUs. A cost on the root would not change what S-2 calculates.
- `do wr` saves the change.

![Stage 4](images/07-config-vlan20-cost.png)

---

### ✅ Stage 5 — S-2 After the Change

```text
S-2# show spanning-tree
VLAN0001
  Root ID    Priority    32769    Address 0001.C7B0.CE48
             Cost        19       Port    23 (FastEthernet0/23)
Interface        Role Sts Cost      Prio.Nbr Type
Fa0/24           Altn BLK 19        128.24   P2p
Fa0/23           Root FWD 19        128.23   P2p          <-- ✅ unchanged

VLAN0010
  Root ID    Priority    32778    Address 0001.C7B0.CE48
             Cost        19       Port    23 (FastEthernet0/23)
Interface        Role Sts Cost      Prio.Nbr Type
Fa0/1            Desg FWD 19        128.1    P2p
Fa0/24           Altn BLK 19        128.24   P2p
Fa0/23           Root FWD 19        128.23   P2p          <-- ✅ unchanged

VLAN0020
  Root ID    Priority    32788    Address 0001.C7B0.CE48
             Cost        18                              <-- ⬇️ was 19
             Port        24 (FastEthernet0/24)           <-- 🔄 was Fa0/23
Interface        Role Sts Cost      Prio.Nbr Type
Fa0/11           Desg FWD 19        128.11   P2p
Fa0/24           Root FWD 18        128.24   P2p          <-- ✅ NEW root port (VLAN 20)
Fa0/23           Altn BLK 19        128.23   P2p          <-- 🔴 NEW blocked port (VLAN 20)
```

**🔎 Analysis**

| VLAN | Root port before | Root port after | Changed? |
|:----:|:----------------:|:---------------:|:--------:|
| 1 | Fa0/23 | Fa0/23 | ❌ |
| 10 | Fa0/23 | Fa0/23 | ❌ |
| **20** | Fa0/23 | **Fa0/24** | ✅ |

![Stage 5a](images/08-s2-vlan1-10-after.png)

![Stage 5b](images/09-s2-vlan20-after.png)

---

### ✅ Stage 6 — The Proof: Both Trunks Carry Traffic

```text
S-2# show interfaces trunk
Port        Vlans in spanning tree forwarding state and not pruned
Fa0/23      1,10                              <-- ✅ VLAN 1 + VLAN 10
Fa0/24      20                                <-- ✅ VLAN 20
```

**Before → After**

| Trunk | Before | After |
|-------|:------:|:-----:|
| **Fa0/23** | 1, 10, 20 | **1, 10** |
| **Fa0/24** | none | **20** |

✅ **Both links are now active, each for different VLANs.** That is load sharing without breaking STP's loop protection.

![Stage 6](images/10-s2-trunk-after.png)

---

## 🔄 Before vs After

```text
 BEFORE                                    AFTER (spanning-tree vlan 20 cost 18)
 ──────                                    ─────────────────────────────────────
 S-1 ══ Fa0/23 ══ S-2                      S-1 ══ Fa0/23 ══ S-2
      VLAN 1, 10, 20  🟢                        VLAN 1, 10  🟢

 S-1 ══ Fa0/24 ══ S-2                      S-1 ══ Fa0/24 ══ S-2
      (all VLANs blocked)  🔴                   VLAN 20  🟢
                                                (VLAN 1, 10 blocked here) 🔴
```

---

## 🧠 Why It Works

1. 🔁 With **PVST+**, STP runs **a separate instance for every VLAN**. Each VLAN elects its own root and its own port roles.
2. 🧮 The root path cost in VLAN 20 on S-2 is now **18 via Fa0/24** versus **19 via Fa0/23**. The lowest cost wins, so Fa0/24 becomes the root port **for VLAN 20 only**.
3. 🛡️ The other VLANs keep cost 19 on both ports, so the sender port ID still picks Fa0/23 for them.
4. 🔒 Each VLAN still has **exactly one forwarding path**, so there is no loop.

> ⏳ **Maintenance note:** the new root port in VLAN 20 must pass through Listening and Learning (about 30 seconds in classic STP) before it forwards. VLANs 1 and 10 are not touched because they run in separate STP instances. Make this change in a maintenance window.

---

## ⚖️ Global Cost vs Per-VLAN Cost

| | `spanning-tree cost 18` | `spanning-tree vlan 20 cost 18` |
|---|:---:|:---:|
| Applies to | **All VLANs** on the port | **One VLAN** only |
| Previous cost lab result | Whole link swapped | n/a |
| This lab result | n/a | **VLAN 20 moved, VLANs 1 and 10 stayed** |
| Use case | Prefer one link overall | **Load sharing across links** |

---

## 🛠️ Commands Reference

```bash
! ---- Per-VLAN path control ----
interface fastEthernet 0/24
 spanning-tree vlan 20 cost 18
 spanning-tree vlan 20 port-priority 64     ! sender-side tuning (on the root)

! ---- Verify ----
show spanning-tree
show spanning-tree vlan 20
show interfaces trunk
show vlan brief
show vtp status

! ---- Save ----
write memory
```

---

## 🎓 Key Takeaways

1. 🔀 **STP can be customized per VLAN.** `spanning-tree vlan <id> cost <n>` changes only that VLAN's path.
2. ⚡ **Without customization, one trunk is wasted.** S-2 Fa0/24 forwarded **none** until the change.
3. ✅ **After the change, both trunks work.** Fa0/23 carries VLANs 1 and 10, Fa0/24 carries VLAN 20.
4. 🧩 **PVST+ means one STP instance per VLAN.** The priority values 32769, 32778 and 32788 are 32768 plus the VLAN ID.
5. 👑 **The root was S-1 in all VLANs** because of the lowest MAC. Only the path on S-2 was customized.
6. 🎯 **Change cost on the non-root switch's receiving port.** Costs on the root do not affect the neighbor's calculation.
7. 🔎 **`show interfaces trunk` is the quickest proof** of which VLANs are really forwarding on each trunk.
8. 📡 **VTP kept both VLAN databases identical** (same domain, revision 5, same MD5 digest), so VLANs 10 and 20 only had to be created once.

---

## 🚀 Next Labs

- [ ] Add **ping tests** between PC0 and PC2 (VLAN 10) and PC1 and PC3 (VLAN 20) during and after the change
- [ ] Split the **root bridge** per VLAN: `spanning-tree vlan 10 root primary` on S-1 and `spanning-tree vlan 20 root primary` on S-2
- [ ] **Port priority** as an alternative to cost
- [ ] **EtherChannel** to bundle both links
- [ ] **Rapid PVST+** for faster failover

---

## 📸 Screenshots

**Topology without port labels**

![Topology without port labels](images/topology-without-port-labels.png)

---

## 👨‍💻 Author

<div align="center">

**Maaz Khan**
CCNA-Certified Network and NOC Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-maazkhanms-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maazkhanms)
[![GitHub](https://img.shields.io/badge/GitHub-maazkhanms-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/maazkhanms)

⭐ If this lab helped you, give the repo a star!

`#CCNA` `#CCNP` `#STP` `#PVSTPlus` `#VLAN` `#LoadBalancing` `#Switching` `#CiscoPacketTracer`

</div>
