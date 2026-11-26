# IPv6

IPv6 is the 128-bit successor to [[IPv4]]: addresses written as eight hex groups (e.g. `2001:db8::1`) with effectively inexhaustible space and no need for NAT.

**The Intuition:** If IPv4 is a city that ran out of house numbers, IPv6 is numbering every grain of sand on Earth — and still having numbers left. The space is so large that every device can have its own globally unique address again.

## Anatomy: 128 bits, 8 hextets

```text
2001:0db8:0000:0000:0000:ff00:0042:8329
└─ 8 groups of 16 bits (hextets), hex digits ─┘
```

Total space: 2¹²⁸ ≈ 3.4 × 10³⁸ addresses — about 10²⁸ per human alive.

## Compression rules (exactly two)

1. **Drop leading zeros** in any group: `0db8` → `db8`, `0042` → `42`.
2. **One `::`** replaces the *longest* run of all-zero groups (only once per address):

```text
2001:0db8:0000:0000:0000:ff00:0042:8329
→ 2001:db8::ff00:42:8329

fe80:0000:0000:0000:0000:0000:0000:0001
→ fe80::1

::1            loopback (like 127.0.0.1)
::             unspecified (like 0.0.0.0)
```

So `2001:db8::1` and `2001:0DB8:0:0:0:0:0:1` are the same address (case-insensitive).

## Address types (no broadcast)

| Type | Prefix | Purpose | Example |
|------|--------|---------|---------|
| Global unicast | `2000::/3` | Public Internet address | `2001:db8::1` |
| Link-local | `fe80::/10` | Single-link only, auto-configured | `fe80::1` → [[Loopback and Link Local Addresses]] |
| Unique local | `fc00::/7` | Private, like RFC 1918 | `fd00::1` |
| Multicast | `ff00::/8` | One-to-many (replaces broadcast) | `ff02::1` (all nodes) |
| Loopback | `::1/128` | This host | `::1` |

Broadcast doesn't exist in IPv6 — multicast covers it, which is one reason IPv6 networks are quieter.

## What's actually different (beyond length)

- **No NAT needed** — every device can be globally addressable; firewalls still filter, but address translation is gone.
- **No header checksum** — bit errors are caught at L2/L4; routers skip recomputing it, so forwarding is faster.
- **Autoconfiguration (SLAAC)** — a host builds its own address from the router's prefix + its interface ID; no DHCP required (though DHCPv6 exists for managed networks).
- **Bigger, simpler header** — fixed 40 bytes, extension headers chain after it instead of cramming options into the base header.
- **Fragmentation only at the source** — routers never fragment; they send ICMPv6 "Packet Too Big" and the sender adjusts (PMTU discovery).

## Coexistence with IPv4

The Internet runs **dual-stack**: hosts carry both an IPv4 and an IPv6 address, preferring IPv6 when available. Check your own:

```bash
ip addr | grep inet6        # Linux
ipconfig                    # Windows — look for "IPv6 Address"
```

```js
// Node resolves both via DNS (A → IPv4, AAAA → IPv6):
await dns.resolve4('example.com');   // A
await dns.resolve6('example.com');   // AAAA
```

Transition mechanisms (tunneling, NAT64) exist, but the trend is native dual-stack everywhere.

---

## Practice (try before peeking)

1. Compress `2001:0db8:0000:0000:0001:0000:0000:0001` as far as legal.
2. Why is there no broadcast in IPv6, and what replaces it?
3. Your laptop has both `192.168.1.5` and `fe80::a1b2:...`. Which one can reach the Internet, and why?

<details><summary>Answers</summary>

1. `2001:db8::1:0:0:1` — the longest zero-run is the `0:0` in the middle… careful: the runs are `0:0` (groups 3–4) vs `0:0` (groups 6–7), tied length. Tie-break: compress the *leftmost* longest run → `2001:db8::1:0:0:1`. (Either single `::` placement parses, but leftmost is canonical per RFC 5952.)
2. Broadcast wakes every host on a link, which doesn't scale; IPv6 uses scoped **multicast** (e.g. `ff02::1` all-nodes) so only subscribers pay attention.
3. Neither directly: `192.168.1.5` is private (needs NAT via the router's public IP), and `fe80::/10` is link-local (never routed). Internet-bound traffic uses the global unicast address (or the NATed IPv4 path).

</details>

---

**Common traps:**
- Using `::` twice in one address — legal only once (otherwise ambiguous)
- Forgetting link-local needs a zone/interface: `ping fe80::1%eth0`, not bare `fe80::1`
- Assuming IPv6 means "no firewall needed" — globally addressable ≠ globally reachable
- Treating `::ffff:192.168.1.1` (IPv4-mapped) as a real IPv6 address — it's a dual-stack compatibility shim

---

**Takeaway:** IPv6 is 128-bit hex addressing with room to spare — autoconfigured, NAT-free, and running alongside IPv4 in dual-stack.


**Up:** [[IP Basics_Index]]
