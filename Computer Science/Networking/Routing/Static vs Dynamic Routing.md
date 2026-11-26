# Static vs Dynamic Routing

Static routing means an admin hand-writes [[Routing Tables|table]] rows; dynamic routing means routers learn rows by exchanging reachability information with neighbours — use static where the topology is tiny and stable, dynamic where it is large or keeps changing.

**The Intuition:** Static routes are sticky notes on your monitor with directions to three places. Dynamic routing is a group chat where neighbours constantly post "road closed" / "new shortcut" updates so everyone's map stays fresh.

## Side by side

| | Static | Dynamic ([[Basic OSPF Concepts|OSPF]], [[Basic BGP Concepts|BGP]], …) |
|---|---|---|
| Who writes the row | Admin, by hand | A routing protocol, from neighbour gossip |
| Adapts to failures | No — goes stale until a human fixes it | Yes — reconverges around failures |
| Overhead | Zero chatter | Hello packets, updates, CPU/memory |
| Fits | Home LAN, stub branch, a default route | Enterprise, ISP, Internet core |

Your home router is almost entirely static plus one DHCP-learned [[Default Gateway|default]]; the Internet core is ~75k autonomous systems trading [[Basic BGP Concepts|BGP]] announcements.

## When static wins

```text
# tiny branch office: everything remote goes up one link
ip route 0.0.0.0/0 via 203.0.113.1
```

One default, zero protocol overhead, perfectly predictable. Static is also the tool for pinning odd exceptions (a `/32` via a special next hop) regardless of what the dynamic protocol says.

## When dynamic wins

The moment two paths exist, or links flap: a protocol notices the dead neighbour, withdraws the route, and the [[Routing Tables|table]] reconverges — no 2 a.m. admin session. Price: every router spends CPU/RAM tracking the topology, and misconfigurations can flap or leak (a bad announcement pulling traffic toward you).

## They mix freely

Most real tables are layered: connected + DHCP + a few statics + protocol-learned rows. Equal-prefix ties fall back to admin distance / metric — statics usually outrank dynamic on the same box, so a stray static can shadow a live protocol route.

---

## Practice (try before peeking)

1. A café has one ISP uplink and five PCs. Static or dynamic — and what single row carries all outbound traffic?
2. A campus adds a second uplink for redundancy. What breaks if both uplinks are pure static defaults?
3. A router learns `10.5.0.0/16` via OSPF, but an admin also typed a stale static for it. Which is used, and what's the failure mode when the real path moves?

<details><summary>Answers</summary>

1. Static — one default `0.0.0.0/0` via the ISP box. A protocol buys nothing with one exit.
2. Failover doesn't happen by itself: the dead default stays in the table and half (or all) outbound traffic blackholes until someone edits it. Either a protocol or tracked/floating statics are needed.
3. The static (lower admin distance on most platforms) — traffic keeps following the dead next hop even though OSPF knows the new path. Fix: remove the static or raise its distance so it acts as backup only.

</details>

---

**Common traps:**
- Static that outlives the topology — works for months, then silently blackholes after a renumber
- Redistributing everything between protocols — one leak floods domains that never wanted those routes
- Assuming dynamic means correct — it converges on what neighbours *claim*; a lying/misconfigured peer poisons everyone
- Running a protocol on a single-homed stub — all cost, no benefit

---

**Takeaway:** Static for small-and-stable, dynamic for big-or-changing — and audit the statics first whenever failover doesn't fail over.


**Up:** [[Routing_Index]]
