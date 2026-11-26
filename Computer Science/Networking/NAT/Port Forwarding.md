# Port Forwarding

Port forwarding is a static [[DNAT]] rule that sends traffic arriving at the router's public IP on a chosen port to a fixed private host and port inside — the manual doorway through NAT for servers, games, and cameras.

**The Intuition:** Port forwarding is reserving a labeled slot at the reception desk: "anything marked GAME goes to Room 30." Without the label rule, the receptionist (NAT) bins every unexpected parcel.

## How it looks

Router admin page (or `iptables`) — one row per service:

```text
Rule:  ext 203.0.113.7:25565 (TCP+UDP)  →  192.168.1.30:25565   (Minecraft PC)
Rule:  ext 203.0.113.7:8080  (TCP)      →  192.168.1.20:80     (webcam)
```

Packet walk:

```text
Friend → 203.0.113.7:25565 → [router matches rule] → 192.168.1.30:25565 → game server
Reply: 192.168.1.30:25565 → [router un-translates] → friend, from 203.0.113.7:25565
```

Setup checklist:

```bash
# 1. Pin the server: static DHCP lease so .30 never drifts
# 2. Add the forward (example Linux):
iptables -t nat -A PREROUTING -p tcp --dport 25565 -j DNAT --to-destination 192.168.1.30:25565
iptables -A FORWARD -p tcp -d 192.168.1.30 --dport 25565 -j ACCEPT
# 3. Allow the host firewall:
sudo ufw allow 25565/tcp
# 4. Test from OUTSIDE (phone data, not LAN Wi-Fi) — hairpin lies to you
```

## Automatic cousins

| Method | Who writes the rule | Fits |
|---|---|---|
| Manual forward | you, in the router UI | servers, cameras — permanent |
| UPnP / NAT-PMP / PCP | the app itself asks | game consoles, torrent clients — temporary |
| DMZ host | you, "forward everything" | last-resort testing only — exposes the whole machine |

UPnP is convenient and a classic LAN-side attack surface — malware can open its own doors. Leave it off unless consoles demand it.

---

## Practice (try before peeking)

1. Friends can't join your `192.168.1.30:25565` server via your public IP, but you can join via `192.168.1.30` on LAN. What's missing?
2. You forward `:8080 → .20:80` but the camera page never loads. Forward rule verified correct — name two other suspects.
3. Your router's WAN IP is `100.64.5.9` but `curl ifconfig.me` says `203.0.113.9`. Will port forwarding work?

<details><summary>Answers</summary>

1. No inbound mapping: add a forward `PUBLIC:25565 → 192.168.1.30:25565` (TCP+UDP for Minecraft). LAN works because it never crosses NAT; the Internet needs the [[DNAT]] doorway.
2. (a) The camera PC's own firewall still blocks :80 — allow it. (b) The camera's IP changed via DHCP — pin a static lease so the forward keeps pointing at it.
3. No — you're behind ISP CGNAT (`100.64/10` on WAN). Your forward only opens *your* router; the carrier NAT above you drops inbound first. Options: ask the ISP for a real public IP, use a VPS relay / tunnel (Tailscale, Cloudflare Tunnel), or go IPv6.

</details>

---

**Common traps:**
- Testing from inside the LAN and declaring victory — many routers lack hairpin NAT, so LAN-via-public-IP fails even when the outside world works (and vice versa); always test on mobile data
- Forwarding TCP only for a game that needs UDP too — check both; forward both when unsure
- DHCP drift — forward to a hostname/lease that moves; reserve the IP
- DMZ as a "fix" — forwards *all* ports to one host; fine for 10 minutes of diagnosis, reckless as a permanent setup
- Confusing outbound allowance with inbound reachability — see [[NAT and Inbound Outbound Connections]]

---

**Takeaway:** Port forwarding pins one public port to one inside host — the deliberate hole NAT otherwise never opens.


**Up:** [[NAT_Index]]
