# PAT

Port Address Translation multiplexes many private sessions onto **one** public IP by giving each a unique external source port — the port number is what tells the replies apart.

**The Intuition:** PAT is an apartment building with one street address but numbered mailboxes. Fifty flats share "12 Main St" — the flat number (port) decides whose letter is whose. Without the number, the postman (router) can't deliver.

## How it works

Classic [[SNAT]] maps one private IP → one public IP (needs a pool). PAT adds ports, so one public IP serves thousands of sessions:

```text
192.168.1.5:52341  ─┐
                     ├─→  203.0.113.7:61001 (.5's browser)
192.168.1.5:52342  ─┘          203.0.113.7:61002 (.5's second tab)

192.168.1.9:44012  ───→  203.0.113.7:61003 (.9's laptop)
192.168.1.20:53411 ───→  203.0.113.7:61004 (.20's game)
```

One public IP, four sessions — demultiplexed purely by external port. Home routers call this NAPT; "PAT" and "NAT overload" are the same thing.

Theoretical cap per public IP: ~65k ports minus reserved (<1024) ≈ **~64k simultaneous sessions** — a busy office or CGNAT node can genuinely exhaust this (port exhaustion → new connections fail while old ones work).

## PAT vs basic NAT

| | Basic (1:1) NAT | PAT / NAPT (many:1) |
|---|---|---|
| Mapping | one public IP per host | one public IP for all hosts |
| Needs | public pool ≥ host count | single public IP |
| Tracks | IPs only | IPs **+ ports** |
| Who uses it | 90s enterprises, some CGNAT pools | every home router, hotspots, cloud NAT gateways |

```bash
# see the table live on Linux:
conntrack -L -n | head
# tcp  ESTABLISHED  src=192.168.1.5 dst=93.184.216.34 sport=52341 dport=443 src=93.184.216.34 dst=203.0.113.7 sport=443 dport=61001 [ASSURED]
```

---

## Practice (try before peeking)

1. Five housemates stream video behind one public IP. Why doesn't anyone receive anyone else's chunks?
2. An office of 200 people shares one public IP and at 9am new connections start failing, though existing ones are fine. Diagnosis?
3. Is your home router doing SNAT, PAT, or both?

<details><summary>Answers</summary>

1. Each TCP/UDP flow got a distinct external source port at the router. Return packets addressed to `PUBLIC:6100x` map back to exactly one inside socket — the port is the session key.
2. PAT port exhaustion: ~64k ports shared across 200 users × tabs × background connections runs dry at peak. Fix: add a second public IP to the pool, shrink timeouts, or move heavy users off.
3. Both — PAT is layered on SNAT. The source IP is rewritten (SNAT) *and* the source port is rewritten to a unique value (PAT). Consumer "NAT" almost always means SNAT+PAT together.

</details>

---

**Common traps:**
- Protocols that bury ports/IPs in payload (active FTP, old SIP, some games) breaking under PAT — needs ALG, passive mode, or UPnP/NAT-PMP
- Two hosts wanting the *same* external port (e.g. both hosting `:25565`) — impossible on one IP; remap one to a different external port via [[DNAT]]
- Blaming bandwidth for port-exhaustion stalls — symptom is "old tabs work, nothing new connects"
- Assuming PAT gives inbound reachability — it doesn't; unsolicited inbound still needs [[Port Forwarding]]

---

**Takeaway:** PAT squeezes a whole network through one public IP by numbering every session with a unique port.


**Up:** [[NAT_Index]]
