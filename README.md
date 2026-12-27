# Packet Tracer Lab: Observe Traffic Flow in a Routed Network

A demonstration of why splitting one large LAN into several routed IP networks makes a network more efficient. ARP broadcasts are traced in Simulation mode, first in a single flat network and then after the departments are separated by a router.

**Tools:** Cisco Packet Tracer · **Topics:** broadcast domains, ARP, DHCP, subnets, routing between LANs, Simulation mode

---

## Scenario

XYZ LLC is a growing startup with about 150 devices on a single IPv4 network shared by all departments. Network delays are increasingly noticeable. The goal is to demonstrate how routing between separate department networks improves efficiency.

| | Before (Part 1) | After (Parts 2–3) |
|---|---|---|
| Design | One IP network for all departments | One IP network per department, joined by the Edge router |
| ARP broadcasts reach | Every host and switch in the company | Only the hosts in one department |

---

## Part 1: Traffic flow in the unrouted LAN

1. Note the IP address of **Sales 1** and clear its ARP cache (`arp -a`, then `arp -d` if entries exist).
2. Switch to **Simulation mode**.
3. From **Sales 2**, ping Sales 1 and step through with **Capture then Forward**.
4. Inspect the first PDU, then continue until a differently colored PDU appears at Sales 2.

![ARP request flooding the flat LAN](screenshots/01-unrouted-arp.png)

### Findings

| Question | Answer |
|---|---|
| Why is the destination MAC a broadcast address? | Sales 2 knows only Sales 1's IP address, not its MAC address. It sends an **ARP request** to `FFFF.FFFF.FFFF` asking who owns that IP |
| Who processes the ARP request? | Every switch and every host in the LAN. Switches flood it out all ports, and each host must examine it and discard it if it is not the target |
| Effect on efficiency | Broadcast traffic grows with the number of devices and wastes processing time on every host. With ~150 devices the delay becomes noticeable |
| What is the second PDU? | The **ICMP echo request** (ping), sent once the ARP reply supplied the MAC address |

---

## Part 2: Reconfigure the network to route between LANs

### Step 1: Rewire the switches to the Edge router
- Accounting switch ↔ Finance switch link: move the Accounting side to Edge router **GigabitEthernet1/0**.
- Finance switch ↔ Sales switch link: move the Finance side to the next free GigabitEthernet port on the Edge router.

The activity checker confirms: Finance switch → `GigabitEthernet1/0`, Sales switch → `GigabitEthernet2/0`.

### Step 2: Renew the hosts' addresses
On each of the four Finance and Sales hosts:
```
ipconfig /renew
```
The Edge router runs a DHCP server with a pool per interface.

![Finance 2 addressing](screenshots/02-finance-ipconfig.png)

### Resulting networks

| Department | Network | Example |
|---|---|---|
| Accounting | `192.168.1.0/24` | unchanged |
| Finance | `192.168.2.0/24` | Finance 1 `192.168.2.2`, Finance 2 `192.168.2.3`, gateway `192.168.2.1` |
| Sales | its own `/24` network (check `ipconfig` on Sales 1 / Sales 2) | gateway is the Edge router's Sales interface |

---

## Part 3: Traffic flow in the routed network

1. Clear the ARP cache on Sales 2.
2. In Simulation mode, ping Sales 1 from Sales 2 and step through the PDUs.
3. Repeat by pinging hosts in other departments and the Internet server.

![ARP stays inside the department](screenshots/03-routed-arp.png)

### Findings

| Question | Answer |
|---|---|
| Which devices receive the ARP broadcast now? | Only the Sales switch and the hosts in the Sales network. The router does not forward broadcasts, so other departments never see it |
| Benefit of multiple IPv4 networks (subnets)? | Smaller broadcast domains: less unnecessary traffic and processing, better performance, and easier management and control of each department |

---

## Key takeaways

- A **router does not forward broadcasts**, so each router interface separates one broadcast domain from another.
- On a flat network every ARP request disturbs every device. When networks are split, the disturbance is limited to one department.
- Hosts in different subnets reach each other through their **default gateway** (the router interface in their own network).
- DHCP on the router hands out addresses that match each department's network, and hosts must renew (`ipconfig /renew`) to move to the new one.

## Troubleshooting

| Problem | Fix |
|---|---|
| No ARP request is visible | The ARP cache was not empty. Clear it with `arp -d` before pinging |
| Host still has a `192.168.1.x` address after rewiring | Run `ipconfig /renew`. If that fails, wait with *Fast Forward Time* and retry, or toggle IP Configuration from Static to DHCP |
| `ipconfig` shows `169.254.x.x` or `0.0.0.0` | The cable is not connected to the correct router port yet, or DHCP is not ready |
| Activity checker still marks a host's IP incorrect | Verify with `ipconfig`, then reopen the Activity Results window and click *Check Results* again. Fast Forward Time first |
| First ping times out | Normal. ARP is resolving the MAC address |

## What I learned

- What a broadcast domain is and why large flat LANs become inefficient
- Why ARP requests are broadcasts and which devices have to process them
- How placing a router between LANs confines broadcasts to each network
- How DHCP on a router supplies different address ranges per interface
- How to use Simulation mode to prove behavior instead of just describing it

## Files

```
.
├── README.md
├── observe-traffic-flow-routed-network.pka    # Packet Tracer activity file
└── screenshots/
    ├── 01-unrouted-arp.png
    ├── 02-finance-ipconfig.png
    └── 03-routed-arp.png
```

## Source

Based on the Cisco Networking Academy Packet Tracer activity *Observe Traffic Flow in a Routed Network*.
