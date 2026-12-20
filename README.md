<div align="center">

# 🛂 Static NAT Lab

**One private address, one public address, translated both ways by the border router.**

![Cisco IOS](https://img.shields.io/badge/Cisco-IOS-1BA0D7)
![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-9.0-orange)
![NAT](https://img.shields.io/badge/NAT-Static%20(1%3A1)-red)
![Routing](https://img.shields.io/badge/Routing-Static%20%7C%20Default-green)
![Level](https://img.shields.io/badge/Level-CCNA-blue)

![Static NAT topology](images/topology.svg)

</div>

## 📑 Contents

- [Overview](#-overview)
- [Addressing](#-addressing)
- [NAT Mapping](#-nat-mapping)
- [Configuration](#-configuration)
- [How the Translation Works](#-how-the-translation-works)
- [Run the Lab](#-run-the-lab)
- [Repository Structure](#-repository-structure)

## 🔎 Overview

Private addresses such as 10.0.0.0/24 cannot be routed on the internet. **Network Address Translation** lets a router swap them for public ones at the border. In this Cisco Packet Tracer lab, **Router0** sits between the inside network and the serial link to **Router1**. A **static NAT** entry ties the inside host **PC0 (10.0.0.10)** to the public address **200.1.1.10**, so Server0 on the outside sees PC0 as 200.1.1.10, and the entry also works in the other direction.

| Routers | Switches | PCs | Servers | NAT entries |
|:---:|:---:|:---:|:---:|:---:|
| 2 (Cisco 2911) | 1 (Catalyst 2960-24TT) | 2 | 1 | 1 |

## 🌐 Addressing

| Device | Interface | IP address | Mask | Gateway |
|---|---|---|---|---|
| Router0 | Gi0/0 (inside) | 10.0.0.1 | 255.255.255.0 | n/a |
| Router0 | Se0/0/0 (outside) | 200.1.1.1 | 255.255.255.0 | n/a |
| Router1 | Se0/0/0 | 200.1.1.2 | 255.255.255.0 | n/a |
| Router1 | Gi0/0 | 8.8.8.1 | 255.255.255.0 | n/a |
| PC0 | Fa0 | 10.0.0.10 | 255.255.255.0 | 10.0.0.1 |
| PC1 | Fa0 | 10.0.0.20 | 255.255.255.0 | 10.0.0.1 |
| Server0 | Fa0 | 8.8.8.10 | 255.255.255.0 | 8.8.8.1 |

Router0 provides the clock rate on the serial link. The full link list is in [`docs/cabling.md`](docs/cabling.md).

## 🔁 NAT Mapping

| Inside local (private) | Inside global (public) | Type |
|---|---|---|
| 10.0.0.10 (PC0) | 200.1.1.10 | Static, one to one |

Routing that supports the lab:

| Router | Destination | Next hop |
|---|---|---|
| Router0 | 0.0.0.0/0 | 200.1.1.2 |
| Router1 | 10.0.0.0/24 | 200.1.1.1 |

## ⚙️ Configuration

**Router0, the NAT router**

```cisco
interface GigabitEthernet0/0
 ip address 10.0.0.1 255.255.255.0
 ip nat inside
!
interface Serial0/0/0
 ip address 200.1.1.1 255.255.255.0
 ip nat outside
 clock rate 2000000
!
ip nat inside source static 10.0.0.10 200.1.1.10
ip route 0.0.0.0 0.0.0.0 200.1.1.2
```

**Router1**

```cisco
interface GigabitEthernet0/0
 ip address 8.8.8.1 255.255.255.0
!
interface Serial0/0/0
 ip address 200.1.1.2 255.255.255.0
!
ip route 10.0.0.0 255.255.255.0 200.1.1.1
```

| Command | Purpose |
|---|---|
| `ip nat inside` | Marks Gi0/0 as the side where the private addresses live |
| `ip nat outside` | Marks Se0/0/0 as the side that faces the public network |
| `ip nat inside source static 10.0.0.10 200.1.1.10` | Creates the permanent one-to-one translation |
| `ip route 0.0.0.0 0.0.0.0 200.1.1.2` | Sends everything else out to Router1 |

The full files are in [`configs/`](configs/).

## 🔄 How the Translation Works

![Packet translation](images/translation.svg)

When PC0 sends a packet to Server0, Router0 rewrites the **source** address from 10.0.0.10 to 200.1.1.10. When Server0 answers, or starts a conversation by itself, the packet is addressed to 200.1.1.10 and Router0 rewrites the **destination** back to 10.0.0.10.

## ▶️ Run the Lab

1. Install **Cisco Packet Tracer 9.0** or newer.
2. Clone the repository:
   ```bash
   git clone https://github.com/mohamed-bensakar/Static-NAT.git
   ```
3. Open `Static-NAT.pkt` and wait for the link lights to turn green.
4. On **PC0**, open **Desktop > Command Prompt** and run:
   ```text
   C:\> ping 8.8.8.10
   ```
5. Check the translation with the [verification guide](docs/verification.md).
6. See [troubleshooting](docs/troubleshooting.md) if the ping fails.

## 📂 Repository Structure

```text
Static-NAT/
├── README.md
├── Static-NAT.pkt
├── configs/              # running-config of both routers and the switch
├── docs/
│   ├── cabling.md
│   ├── verification.md
│   └── troubleshooting.md
└── images/
    ├── topology.svg
    └── translation.svg
```

## 👤 Author

**Mohamed Bensakar** · IT Infrastructure | Networking | Cybersecurity
GitHub: [@mohamed-bensakar](https://github.com/mohamed-bensakar)
