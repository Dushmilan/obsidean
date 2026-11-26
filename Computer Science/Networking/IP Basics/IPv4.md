# IPv4

IPv4 is the original 32-bit Internet addressing system: every network interface gets an address written as four decimal octets (e.g. `192.168.1.10`).

**The Intuition:** IPv4 is a city with ~4.3 billion house numbers. The city filled up, so residents started sharing houses ([[Public vs Private IPs|NAT]]) while a bigger city was built next door ([[IPv6]]).

## Anatomy: 32 bits, 4 octets

An IPv4 address is 32 bits, written as four 8-bit groups in dotted decimal:

```text
192.168.1.10
11000000 . 10101000 . 00000001 . 00001010   ← binary
   192   .    168    .     1     .    10     ← decimal (0–255 each)
```

**Key facts:**
- Total space: 2³² ≈ **4.3 billion** addresses.
- Every address splits into a **network portion + host portion** — where the split falls is decided by the [[Subnet Masks|subnet mask]] / [[CIDR]] prefix.
- Addresses attach to **interfaces**, not machines: a laptop on Wi-Fi + Ethernet has two addresses.

## The historic classes (know them, don't use them)

Classful addressing (pre-1993) carved the space by first octet:

```text
Class A   1.0.0.0 – 126.255.255.255      /8    huge networks (few)
Class B   128.0.0.0 – 191.255.255.255    /16   medium networks
Class C   192.0.0.0 – 223.255.255.255    /24   small networks (many)
Class D   224.0.0.0 – 239.255.255.255          multicast (no hosts)
Class E   240.0.0.0 – 255.255.255.255          experimental
```

Classes were wasteful (a Class B hands out 65k addresses whether you need them or not) and were replaced by [[CIDR]]. Classes still appear in exams and legacy docs — that is their only remaining habitat.

## Special-purpose ranges

```text
10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16   private (RFC 1918) → [[Public vs Private IPs]]
127.0.0.0/8                                   loopback → [[Loopback and Link Local Addresses]]
169.254.0.0/16                                link-local (APIPA) → [[Loopback and Link Local Addresses]]
224.0.0.0/4                                   multicast
255.255.255.255                               limited broadcast (this network only)
0.0.0.0                                       "this host" / default route placeholder
192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24 documentation (safe for examples)
```

## The header (what rides on the wire)

Every IPv4 packet carries a 20-byte (minimum) header:

```text
Version(4) | IHL | DSCP | Total Length
Identification | Flags | Fragment Offset
TTL | Protocol (6=TCP, 17=UDP, 1=ICMP) | Header Checksum
Source Address (32 bits)
Destination Address (32 bits)
```

The two fields that matter most day-to-day: **TTL** (hop counter, decremented per router — its expiry is what `traceroute` exploits, see [[Routing Decisions]]) and **Protocol** (what the payload is).

## Exhaustion: why NAT and IPv6 exist

IANA handed out its last /8 blocks in 2011; regional registries followed. The stopgaps:

1. **[[Public vs Private IPs|NAT]]** — whole LANs hide behind one public address.
2. **[[IPv6]]** — 128-bit space, the actual fix, slowly rolling out via dual-stack.

---

## Practice (try before peeking)

1. How many addresses does `10.0.0.0/8` hold, and how many are usable for hosts?
2. Is `192.168.1.0` a valid host address on a `/24`? What about `192.168.1.255`?
3. Why did classful addressing waste address space?

<details><summary>Answers</summary>

1. 2³²⁻⁸ = 2²⁴ = 16,777,216 total; minus network + broadcast = 16,777,214 usable hosts.
2. No to both on a `/24`: `.0` is the network address, `.255` is the directed broadcast address. Usable hosts are `.1`–`.254`.
3. Classes came in fixed sizes only (/8, /16, /24). An org needing 300 hosts got a Class B (65,534 hosts) and wasted ~65k addresses — no in-between sizes existed until CIDR/VLSM.

</details>

---

**Common traps:**
- Treating classes as current — they were replaced by CIDR in 1993; `/24` ≠ "Class C" anymore
- Assigning `.0` or `.255` (or any network/broadcast address) to a host
- Thinking each *device* has one IP — it's per *interface*
- Writing octets > 255 or with leading zeros (`192.168.001.010` — some parsers read that as octal)

---

**Takeaway:** IPv4 is 32-bit dotted-decimal addressing with a network+host split — historic, exhausted, and still carrying most traffic via NAT.


**Up:** [[IP Basics_Index]]
