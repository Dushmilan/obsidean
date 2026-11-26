# SNAT

Source NAT rewrites the **source** IP (and usually source port) of outbound packets so many private hosts can share one public IP, with the router remembering each mapping to route replies back.

**The Intuition:** SNAT is a school office sending all student letters under the school's address. The secretary logs who sent what in a register; when a reply arrives addressed to the school, she checks the register and slips it into the right student's pigeonhole.

## How it works

Outbound, the NAT router sits at the LAN edge (see [[Public vs Private IPs]]) and rewrites in flight:

```text
LAN:  192.168.1.5:52341  →  [router]  →  source rewritten to 203.0.113.7:61001  →  Internet
Reply: 203.0.113.7:61001 →  [router looks up table]  →  forwarded to 192.168.1.5:52341
```

The translation table holds a 5-tuple per session:

```text
proto | inside (private)        | outside (public)        | state
tcp   | 192.168.1.5:52341      | 203.0.113.7:61001       | ESTABLISHED
tcp   | 192.168.1.9:44012      | 203.0.113.7:61002       | ESTABLISHED
udp   | 192.168.1.20:53411     | 203.0.113.7:61003       | 120s timeout
```

- Source IP changes; destination untouched.
- Source port usually rewritten too (that's [[PAT]] — almost all home SNAT is really SNAT+PAT).
- Entries expire: TCP on close/RST or long idle timeout, UDP in tens of seconds — idle SSH or game sessions die if the mapping times out first.

## Where it sits

```text
[private LAN 192.168.1.0/24] → [NAT router, SNAT on wan0] → [ISP] → Internet
```

- Applied on the **egress** interface, outbound direction only.
- Typical spots: home router, corporate edge firewall, cloud NAT gateway, phone carrier (CGNAT stacking a second SNAT layer — see traps).
- Linux equivalent: `iptables -t nat -A POSTROUTING -o wan0 -j MASQUERADE` (MASQUERADE = SNAT that auto-tracks a DHCP public IP).

## SNAT vs the cousins

| | [[SNAT]] | [[DNAT]] | [[PAT]] |
|---|---|---|---|
| Rewrites | source | destination | ports to multiplex (usually layered on SNAT) |
| Direction | outbound-initiated | inbound-initiated | both (as part of either) |
| Answers | "hide many behind one" | "expose one inside host" | "tell sessions apart on one IP" |

---

## Practice (try before peeking)

1. Two laptops (`192.168.1.5` and `192.168.1.9`) both browse `93.184.216.34:443`. The server sees two connections from the same public IP. How does the router keep the replies straight?
2. You `curl ifconfig.me` from your laptop and get `203.0.113.7`, but `ip addr` shows `192.168.1.5`. Which one did SNAT write onto your outbound packets?
3. An idle UDP game session drops after ~60s behind NAT but stays alive on a direct public IP. Why?

<details><summary>Answers</summary>

1. Distinct external source ports: `.5:52341 → :61001`, `.9:44012 → :61002`. Replies to `:61001` go to `.5`, to `:61002` go to `.9` — the port is the demultiplexer.
2. `203.0.113.7` — the router replaced `192.168.1.5` with its own public IP before the packet left. The server never sees the private address.
3. The NAT mapping expired from idleness (UDP has no close signal, so routers age it out fast). Keepalives every ~20s refresh the entry; on a public IP there is no mapping to expire.

</details>

---

**Common traps:**
- Assuming the server sees your private IP — it never does; debug with the public-side capture
- SNAT breaking end-to-end protocols that embed addresses in payload (old FTP/SIP) — needs an ALG/helper or passive mode
- Double SNAT (home router + ISP CGNAT) — outbound still works, but no inbound rule you add on your router can ever be reached
- Mapping timeouts killing idle long-lived sessions — SSH, DB tunnels, and games need keepalives behind NAT

---

**Takeaway:** SNAT rewrites outbound sources so a whole LAN borrows one public face, and the state table routes every answer home.


**Up:** [[NAT_Index]]
