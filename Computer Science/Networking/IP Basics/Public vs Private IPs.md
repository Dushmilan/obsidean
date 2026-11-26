# Public vs Private IPs

A **public** IP is globally unique and routable on the Internet; a **private** IP is reusable inside LANs only (RFC 1918) and reaches the Internet through NAT on the router.

**The Intuition:** A public IP is a direct-dial phone number — anyone in the world can call it. A private IP is an office extension (`x4521`) — it only works inside the building, and the receptionist (NAT) connects outside calls to the right desk.

## The private ranges (RFC 1918) — memorise these

```text
10.0.0.0/8         10.0.0.0 – 10.255.255.255       16.7M addrs   (big orgs)
172.16.0.0/12      172.16.0.0 – 172.31.255.255     1M addrs      (mid-size)
192.168.0.0/16     192.168.0.0 – 192.168.255.255   65k addrs     (home/small office)
```

Key property: routers on the public Internet **drop** packets addressed to these ranges. Your `192.168.1.5` is simultaneously someone else's `192.168.1.5` in another flat — no conflict, because neither ever appears on the wire between networks.

Related: `100.64.0.0/10` (CGNAT shared space, ISPs only — don't use it on your LAN) and IPv6 `fc00::/7` unique-local (see [[IPv6]]).

## NAT: how private hosts reach the Internet

The router holds the LAN's one public IP and rewrites packets in flight:

```text
Outbound:  192.168.1.5:52341 → router rewrites source to 203.0.113.7:61001 → Internet
Inbound:   reply to 203.0.113.7:61001 → router looks up table → forwards to 192.168.1.5:52341
```

- **PAT/NAPT** (what home routers do): multiplex many private hosts onto one public IP using port numbers.
- Consequence: inbound connections die at the router unless you add a **port-forward** rule — this is why self-hosting needs port forwarding, and why peer-to-peer apps do NAT hole-punching.
- NAT is *not* a firewall, though it accidentally hides hosts; filter deliberately anyway.

## Finding yours

```bash
# Private (your interface):
ip addr show        # Linux — inet 192.168.x.x/24
ipconfig            # Windows — IPv4 Address

# Public (your router's face to the world):
curl ifconfig.me
curl icanhazip.com
```

If the two differ, you're behind NAT (normal). If they match, your machine is directly addressed — typical for a VPS, unusual for a laptop.

## Documentation ranges (for examples, never real hosts)

`192.0.2.0/24` (TEST-NET-1), `198.51.100.0/24`, `203.0.113.0/24` — reserved for docs and tutorials, guaranteed to hit nothing real. (This track uses `203.0.113.x` for that reason.)

---

## Practice (try before peeking)

1. Your laptop is `192.168.1.5`, your friend across town is also `192.168.1.5`. Why is nothing broken?
2. You host a game server on `192.168.1.20:25565` but friends can't join via your public IP. What's missing?
3. A startup puts office Wi-Fi on `100.64.0.0/10`. What breaks, and why?

<details><summary>Answers</summary>

1. Private addresses are only significant inside their own LAN and are never routed on the Internet — each NAT domain is its own numbering universe. Your router translates yours to its public IP before anything leaves.
2. A port-forward (NAT rule): external `PUBLIC_IP:25565` → `192.168.1.20:25565`. NAT tracks *outbound* sessions automatically, but unsolicited inbound packets have no table entry and are dropped.
3. `100.64.0.0/10` is carrier-grade NAT space — the ISP may use it between you and the Internet. Overlapping it on the LAN collides with the ISP's own addressing, breaking routing to/through the carrier NAT. Use RFC 1918 space instead.

</details>

---

**Common traps:**
- Putting a public IP on an internal host (or vice versa) and wondering why routing breaks
- Assuming NAT = security — it hides topology, it doesn't filter attacks; run a firewall
- Double NAT (ISP CGNAT + home router) — port forwarding fails silently; check whether your public IP is itself private/CGNAT
- Treating APIPA `169.254.x.x` as "private" — it's [[Loopback and Link Local Addresses|link-local]], a different beast (no router, no Internet, ever)

---

**Takeaway:** Private IPs are reusable LAN-only numbers; NAT at the boundary trades one public address for a whole network behind it.


**Up:** [[IP Basics_Index]]
