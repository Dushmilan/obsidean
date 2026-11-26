# IP Addressing

An IP address is a logical locator split into a **network portion + host portion**: the network part says *which* network, the host part says *which interface on* that network.

**The Intuition:** An IP address is a postal address. The network portion is the postcode (routes the letter to the right town); the host portion is the street + house number (delivers it to the right door). The [[Subnet Masks|subnet mask]] / [[CIDR]] prefix is what tells you where postcode ends and street begins.

## The one idea underneath everything

```text
192.168.1.10/24
├── network: 192.168.1.0     (which LAN)
└── host:    .10             (which interface on it)
```

Two interfaces with the same network portion can talk **directly**; different network portions means traffic goes via a **router** ([[Routing Decisions]]). Everything in this track is a variation on that sentence:

| Topic | Question it answers |
|-------|---------------------|
| [[IPv4]] | How are 32-bit addresses written and carved up? |
| [[IPv6]] | How does the 128-bit successor work? |
| [[Subnet Masks]] | Where exactly is the network/host split? |
| [[CIDR]] | How do we write the split compactly and route aggregates? |
| [[Public vs Private IPs]] | Which addresses work on the Internet vs only inside a LAN? |
| [[Loopback and Link Local Addresses]] | Which addresses never leave the host or the link? |
| [[Routing Decisions]] | Given a destination, direct or via gateway? |

## Addresses live on interfaces

```bash
ip addr show        # Linux: every interface and its address(es)
ipconfig            # Windows
ifconfig            # macOS / older Linux
```

- One interface can hold **multiple** addresses (IPv4 + IPv6 dual-stack, aliases).
- One machine with Wi-Fi + Ethernet + VPN holds several, on different networks.
- Moving networks (home → café) means getting a **new** address — IPs locate you *in* a network, they don't identify *you*.

## Static vs DHCP

| | Static | DHCP |
|---|--------|------|
| Who picks | Admin hard-codes it | Server leases it automatically |
| Use for | Routers, servers, printers, DNS | Laptops, phones, guests |
| Risk | Typos, duplicates | Lease expiry (usually invisible) |

DHCP hands out address + mask + gateway + DNS in one go — four values that answer "who am I, who are my neighbours, how do I leave, how do I resolve names." IPv6 hosts can also self-assign via SLAAC (see [[IPv6]]).

---

## Practice (try before peeking)

1. Two laptops are `192.168.1.10/24` and `192.168.2.10/24`. Same network? How do they communicate?
2. Why does your phone get a different IP at home vs at a café?
3. DHCP gives four things — name them and say what breaks if each is missing.

<details><summary>Answers</summary>

1. Different networks (`192.168.1.0` vs `192.168.2.0`) — packets must go through a router (their configured gateway), even if both plug into the same switch.
2. An IP locates an interface *within a network*, and each network owns its own address range. New network → new address, typically via that network's DHCP.
3. Address (no identity on the LAN), subnet mask (can't tell local from remote → everything misrouted), default gateway (LAN works, Internet doesn't), DNS (IPs work, names don't).

</details>

---

**Common traps:**
- Saying "my laptop's IP" as if it has one — it has one *per interface per network*
- Confusing the address with identity — IPs are locators, reassigned constantly (DHCP, NAT, mobile networks)
- Assuming same switch = same network — VLANs and masks decide, not shared hardware

---

**Takeaway:** An IP address is a network+host locator on an interface — and every other topic here is just detail on one half of that split.


**Up:** [[IP Basics_Index]]
