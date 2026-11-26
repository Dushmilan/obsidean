# Why Private Networks Use NAT

Private networks use NAT because IPv4 has far too few addresses for every device to own a public one — NAT lets a whole LAN reuse private addresses (RFC 1918) behind a single public IP, buying time against exhaustion while adding a convenient (if accidental) layer of isolation.

**The Intuition:** NAT is a company switchboard. A thousand employees have 4-digit extensions that mean nothing outside; the company advertises a handful of real phone numbers, and the operator connects outside calls to the right desk. Nobody needs their own global number.

## Reason 1: IPv4 exhaustion

- IPv4 = 32 bits ≈ **4.3 billion** addresses — fewer than today's phones, laptops, TVs, and sensors combined.
- Giving every device a public IP burned through the pool by the 2010s (APNIC/RIPE exhaustion 2011+).
- NAT multiplexes thousands of hosts onto one public IP via [[PAT]] — the ISP hands your house *one* address for 20+ devices, and it works.

## Reason 2: private addressing only works *with* NAT

- [[Public vs Private IPs|Private ranges]] (`10/8`, `172.16/12`, `192.168/16`) are free, reusable, and never routed on the Internet.
- Reuse means zero coordination: every home can be `192.168.1.0/24` without conflict.
- But reusable = unroutable back: replies to `192.168.1.5` can't find *your* `.5` among millions. NAT at the edge rewrites to the public IP so return traffic has somewhere real to go (see [[SNAT]]).

```text
without NAT:  192.168.1.5 → Internet → "return to 192.168.1.5?? which one?" → LOST
with NAT:     192.168.1.5 → router → 203.0.113.7:61001 → Internet → reply to 203.0.113.7:61001 → router → .5
```

## Reason 3: cheap flexibility + incidental hiding

- **Renumbering freedom:** change ISPs (new public IP) without touching a single inside address — only the NAT rule changes.
- **Topology hiding:** outsiders see one IP, not your 50-device LAN map. This *reduces* exposure but is **not** a firewall — filter deliberately anyway.
- **Cost:** one public IP (or a small pool) instead of paying per device; the reason CGNAT exists at ISP scale.

## The price — what NAT costs you

| Benefit | Cost |
|---|---|
| Saves addresses | Breaks end-to-end: unsolicited inbound dies (needs [[DNAT]] / [[Port Forwarding]]) |
| Hides topology | Breaks protocols embedding IPs in payload (FTP, SIP); complicates P2P gaming/calls |
| Easy renumbering | Extra state + latency at the router; table exhaustion under load |
| IPv4 life-support | Delays the real fix — [[IPv6]] restores end-to-end with ~unlimited space |

---

## Practice (try before peeking)

1. Your ISP gives you one public IP for a house with 15 devices. Which two mechanisms combine to make this work?
2. A manager says "we're behind NAT so we don't need a firewall." What's wrong with this?
3. If NAT solves addressing, why is IPv6 still necessary?

<details><summary>Answers</summary>

1. Private addressing (RFC 1918 reuse inside) + NAT with [[PAT]] at the router (multiplex all sessions onto the one public IP via unique ports).
2. NAT hides inside addresses but forwards any *reply* and any explicitly forwarded port — it filters nothing by intent. Malware calling out, or any [[DNAT]] rule, sails through. A firewall decides what *should* pass; NAT only rewrites.
3. NAT is a workaround with costs: broken inbound, P2P pain, CGNAT double-translation, protocol hacks. IPv6's 128-bit space gives every device a real global address and restores end-to-end connectivity.

</details>

---

**Common traps:**
- Treating NAT as a security boundary — it's address-sharing, not access control
- Hard-coding the public IP into inside configs — it changes; use DDNS and keep inside names private
- Double NAT (ISP CGNAT + home router) — your port forwards silently fail because your "public" IP isn't public
- Designing new protocols that assume end-to-end IPv4 — they will meet a NAT; plan traversal (STUN/TURN/UPnP) or go IPv6

---

**Takeaway:** NAT exists to stretch too few IPv4 addresses across too many devices — reuse private space inside, share one public face outside.


**Up:** [[NAT_Index]]
