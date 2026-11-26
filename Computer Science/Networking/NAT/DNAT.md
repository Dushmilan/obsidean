# DNAT

Destination NAT rewrites the **destination** IP (and usually destination port) of inbound packets so traffic arriving at one public address is delivered to a chosen private host inside.

**The Intuition:** DNAT is a hotel front desk with one street address. A letter arrives for "The Grand, Room 214" — the clerk crosses out the hotel address, writes "Room 214" on it, and sends it upstairs. Outsiders only ever know the one public address.

## How it works

Inbound, the router matches unsolicited packets against a static rule *before* routing:

```text
Internet → 203.0.113.7:8080  →  [router: DNAT rule :8080 → 192.168.1.20:80]  →  192.168.1.20:80
Reply:   192.168.1.20:80 → [router un-DNATs source back to 203.0.113.7:8080] → Internet
```

- Destination IP (and optionally port) changes; source untouched.
- The rule is **static and pre-configured** — unlike [[SNAT]], there is no automatic session to learn from, so the admin must write it down in advance.
- Return traffic is automatically un-translated using connection tracking (`conntrack`).

Linux equivalent:

```bash
# external :8080 → internal web server 192.168.1.20:80
iptables -t nat -A PREROUTING -p tcp --dport 8080 -j DNAT --to-destination 192.168.1.20:80
```

## DNAT is the engine under…

- **[[Port Forwarding]]** — a user-friendly DNAT rule ("send `PUBLIC:25565` to `PC:25565`").
- **Load balancers / reverse proxies** — DNAT (or full proxy) spreading one VIP across a pool.
- **Transparent proxies** — intercept outbound port 80/443 and redirect to a local filter without clients knowing.

```text
DNAT rule table on the router:
ext 203.0.113.7:8080  →  192.168.1.20:80    (webcam)
ext 203.0.113.7:25565 →  192.168.1.30:25565 (game server)
anything else inbound → DROP (no mapping)
```

---

## Practice (try before peeking)

1. Why does outbound browsing work with zero configuration, but hosting a server needs a DNAT rule?
2. You DNAT `203.0.113.7:2222 → 192.168.1.10:22`. A friend SSHes to `203.0.113.7:2222`. What destination does the packet carry when it reaches `192.168.1.10`?
3. Two PCs both need inbound RDP (port 3389) through one public IP. How do you DNAT for both?

<details><summary>Answers</summary>

1. Outbound [[SNAT]] creates a state-table entry on the way out, so the reply is expected. Inbound unsolicited packets match nothing — without a static DNAT rule the router has no idea which inside host should get them, and drops them.
2. `192.168.1.10:22` — the router rewrote both IP and port before forwarding. The server answers `192.168.1.10:22`, and the router rewrites the reply's source back to `203.0.113.7:2222` so the friend's TCP session stays consistent.
3. Give each a different external port: `:3390 → PC1:3389` and `:3391 → PC2:3389`. One public IP can serve both because the external port disambiguates — same trick as [[PAT]] in reverse.

</details>

---

**Common traps:**
- Forwarding the port but forgetting the host firewall — DNAT delivers the packet, the PC's own firewall still has to accept it
- Hairpinning: a LAN PC reaches the server via the *public* IP and gets dropped — cheap routers don't loop internal traffic back through DNAT; use split-DNS or enable NAT hairpin/loopback
- DNAT to a DHCP host — the inside IP drifts and the rule silently breaks; pin the server with a static lease
- Assuming DNAT = security — it *exposes* a host; pair every rule with a firewall allow for exactly that port

---

**Takeaway:** DNAT statically rewrites inbound destinations so one public IP can front chosen inside services.


**Up:** [[NAT_Index]]
