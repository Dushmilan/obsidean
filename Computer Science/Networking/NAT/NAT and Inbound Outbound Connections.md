# NAT and Inbound Outbound Connections

NAT is asymmetric by default: **outbound** connections (inside → outside) work automatically because [[SNAT]] records a return path, while **inbound** connections (outside → inside) are dropped unless a static [[DNAT]] / [[Port Forwarding]] rule tells the router where they belong.

**The Intuition:** NAT is a one-way mirror at a club door. Insiders can look out and walk back in (the bouncer logged them); strangers outside see only their reflection — no entry unless their name is on the list (port-forward rule).

## Outbound: automatic

```text
1. 192.168.1.5:52341 → web 93.184.216.34:443     (LAN → router)
2. router: SNAT+[[PAT]] → 203.0.113.7:61001       (table: 61001 ↔ .5:52341)
3. reply to 203.0.113.7:61001 → router → .5       (expected → forwarded)
```

- Any LAN host can open TCP/UDP/ICMP outward with zero config.
- Reply window is bounded: TCP mapping lives with the connection; UDP typically 30–120s — silence longer than that and the door closes (keepalives!).
- This is why browsing, updates, and `git pull` "just work" behind hotel Wi-Fi.

## Inbound: denied unless invited

```text
Stranger → 203.0.113.7:25565 → [router: any rule for :25565?]
  YES → DNAT to 192.168.1.30:25565        (port-forward hit)
  NO  → DROP                              (no session, no rule, no entry)
```

- The router can't guess among 20 private hosts — so it guesses none.
- Opening inbound needs one of: manual [[Port Forwarding]], app-requested UPnP/NAT-PMP/PCP, or NAT traversal (hole-punching, STUN/TURN relays — how video calls and P2P games connect two NATed peers).
- Consequence chain: self-hosting needs forwards; double CGNAT makes forwards impossible; IPv6 sidesteps all of it with real addresses.

```bash
# which side is broken? test direction separately:
curl example.com            # outbound OK?
# from a VPS / phone data:
nc -zv 203.0.113.7 25565    # inbound OK? (fails = no forward / CGNAT / firewall)
```

---

## Practice (try before peeking)

1. Behind hotel Wi-Fi you can browse but friends can't SSH into your laptop. Normal? What would you need?
2. A security camera uploads motion clips to the cloud fine, but you can't open its live page remotely. Explain the asymmetry.
3. Two NATed phones start a video call with no port forwards and it connects. How?

<details><summary>Answers</summary>

1. Normal. Outbound [[SNAT]] tracks your browsing automatically; inbound SSH is unsolicited and dropped. You'd need a forward on the hotel router (won't happen) — use a reverse tunnel (Tailscale, `ssh -R`, Cloudflare Tunnel) so *both* directions ride an outbound-initiated session.
2. Uploads are outbound-initiated — allowed. Viewing the live page is inbound-initiated — dropped without a forward. Cloud cameras solve this by keeping a persistent outbound connection to the vendor relay; your phone talks to the relay, never directly in.
3. NAT traversal: both phones contact a public rendezvous server (STUN), learn their public mapping, then each sends outbound UDP that punches a return path through its own NAT; media flows over the punched holes, or via a TURN relay if either NAT is too strict. See also [[Why Private Networks Use NAT]] for why this dance exists at all.

</details>

---

**Common traps:**
- "I allowed it outbound" ≠ reachable inbound — separate directions, separate rules
- Assuming a working `ping out` proves the server is reachable — test inbound from a genuinely outside network
- UDP timeout vs TCP thinking — a "connected" game/voice session still dies on NAT idleness; heartbeats are mandatory
- Forgetting the host firewall after the forward — NAT delivers, the OS still decides; check both (and [[Routing Decisions|return routes]] for the reply path)

---

**Takeaway:** Outbound creates its own way back; inbound needs an explicit invitation — that asymmetry is the whole NAT security-and-hosting story.


**Up:** [[NAT_Index]]
