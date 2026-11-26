# Default Gateway

The default gateway is the neighbour a host sends remote-destined packets to when the destination is not on its local subnet — the `0.0.0.0/0` route (or `::/0` in [[IPv6]]) that means "everything else goes here".

**The Intuition:** The default gateway is the front desk of your apartment block. Mail for a neighbour you deliver yourself; everything addressed outside the building goes to the desk, and they worry about the rest of the journey.

## Local vs remote: the one check that matters

The host ANDs the destination against its own [[Subnet Masks|mask]] (see [[IP Addressing]]):

```text
Me: 192.168.1.10/24     Dest: 192.168.1.77   → same net → LOCAL (ARP, send direct)
Me: 192.168.1.10/24     Dest: 142.250.72.14  → different net → REMOTE (frame to gateway 192.168.1.1)
```

Remote packets get wrapped in a frame addressed to the **gateway's MAC**, not the far destination's — the far side's MAC is unknowable on your LAN. Full walkthrough in [[Routing Decisions]].

## Where the gateway comes from

- **Home LAN:** handed out by DHCP alongside your address and DNS (usually `.1` of your subnet).
- **Configured by hand:** servers and routers often pin it statically.
- **[[IPv6]]:** learned via Router Advertisements rather than DHCP in most setups.

A gateway **must live on your own subnet** — if `192.168.1.10/24` points at `192.168.5.1`, the host can't even ARP for it and everything remote breaks.

## What it looks like in the table

It is just a [[Routing Tables|routing-table]] row for `0.0.0.0/0`:

```text
$ ip route
default via 192.168.1.1 dev wlan0
192.168.1.0/24 dev wlan0 scope link
```

Delete that first line and local pings still work while the Internet dies — the classic symptom of a lost gateway.

---

## Practice (try before peeking)

1. Host `10.0.0.5/24` with gateway `10.0.0.1` pings `10.0.0.9` and `10.0.1.9`. Which goes to the gateway, and what does the host ARP for in each case?
2. DHCP gives you `192.168.1.50/24` but no gateway. What works and what breaks?
3. You set the gateway to `192.168.2.1` while your address is `192.168.1.10/24`. What breaks, and why?

<details><summary>Answers</summary>

1. `10.0.0.9` is local — ARP for `10.0.0.9` itself, send direct. `10.0.1.9` is remote — ARP for the gateway `10.0.0.1`, frame the ping to the gateway's MAC.
2. LAN works (direct ARP + delivery), everything off-subnet fails — no route for remote destinations.
3. Everything remote breaks: the gateway is off-subnet so the host has no L2 path to it (ARP for `192.168.2.1` never resolves on `192.168.1.0/24`). Fix: gateway inside your own subnet.

</details>

---

**Common traps:**
- Gateway off-subnet after a mask typo — `/16` vs `/24` confusion moves the boundary under your feet
- Two gateways / two DHCP servers fighting — traffic flaps between uplinks
- Blaming DNS when the gateway is down — test the gateway IP and an outside IP first (see [[How Packets Move Across Networks]])
- Gateway reachable but with no route beyond it — LAN fine, Internet dead; check the router's own table next

---

**Takeaway:** The default gateway is your `0.0.0.0/0` catch-all — same subnet means deliver direct, anything else goes to the gateway's MAC.


**Up:** [[Routing_Index]]
