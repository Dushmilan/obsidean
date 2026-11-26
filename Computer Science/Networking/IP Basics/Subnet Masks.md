# Subnet Masks

A subnet mask is a 32-bit filter that draws the line between the network portion and the host portion of an [[IP Addressing|IP address]]: bitwise-AND it with the address and the network falls out.

**The Intuition:** A subnet mask is a highlighter dragged across an address — highlighted bits are the postcode (network), unhighlighted bits are the house number (host). Same address, different highlighter position, different network.

## The AND operation

A mask is 1s for "network", 0s for "host", written dotted-decimal like an address:

```text
IP:   192.168.1.10     11000000.10101000.00000001.00001010
Mask: 255.255.255.0    11111111.11111111.11111111.00000000
AND ─────────────────────────────────────────────────────
Net:  192.168.1.0      11000000.10101000.00000001.00000000
```

The host must do this AND on **both** its own address and the destination to decide direct vs gateway (see [[Routing Decisions]]).

## Masks, prefixes, and sizes

Mask and [[CIDR]] prefix (`/n` = n one-bits) are the same fact in two notations:

```text
Mask             Prefix   Hosts per subnet (2^h − 2)
/255.0.0.0       /8       16,777,214
/255.255.0.0     /16      65,534
/255.255.255.0   /24      254
/255.255.255.128 /25      126
/255.255.255.192 /26      62
/255.255.255.252 /30      2  (point-to-point links)
```

The `−2` reserves the all-zeros **network address** and all-ones **broadcast address** — neither is assignable to a host (modern `/31`s for point-to-point links are the exception).

## Borrowing bits: a worked split

Take `192.168.1.0/24` (254 hosts — too many for one department) and split it into four `/26` subnets by borrowing 2 host bits:

```text
192.168.1.0/26     hosts .1 – .62       broadcast .63
192.168.1.64/26    hosts .65 – .126     broadcast .127
192.168.1.128/26   hosts .129 – .190    broadcast .191
192.168.1.192/26   hosts .193 – .254    broadcast .255
```

2 borrowed bits → 2² = 4 subnets; 6 host bits left → 2⁶ − 2 = 62 hosts each. Same total addresses, now in isolated broadcast domains.

## Why subnet at all

- **Broadcast containment** — ARP/DHCP broadcasts stay inside the subnet instead of waking the whole organisation.
- **Security/policy boundaries** — firewall rules and ACLs attach to subnets (guest Wi-Fi vs servers).
- **Address hygiene** — structured ranges (`10.<site>.<dept>.<host>`) beat one flat pool.
- **Routing scale** — routers advertise one prefix per subnet instead of per host (aggregated further by [[CIDR]] supernetting).

---

## Practice (try before peeking)

1. Host `10.5.4.23` with mask `255.255.0.0` — what network is it on, and what's the broadcast address?
2. You need 6 subnets with ≥25 hosts each from `172.16.0.0/16`. What prefix do you pick?
3. A host is configured `192.168.1.50/24` with gateway `192.168.2.1`. Symptom?

<details><summary>Answers</summary>

1. `/16` → network `10.5.0.0`, host bits all-ones → broadcast `10.5.255.255`. Usable: `10.5.0.1`–`10.5.255.254`.
2. ≥6 subnets needs 3 borrowed bits (2³ = 8); ≥25 hosts needs 5 host bits (2⁵ − 2 = 30). From a /16: borrow 3 → `/19` (16 + 3), leaving 13 host bits — plenty. Minimal exact: `/19` subnets of up to 8190 hosts; if carving from a smaller block, `/27` (5 host bits, 8 subnets of 30) is the tight answer.
3. Gateway outside the host's subnet — the host ANDs `192.168.2.1` with its /24, concludes the gateway is *remote*, and tries to route *to its gateway* via… its gateway. No traffic leaves. Fix: gateway must be inside `192.168.1.0/24`.

</details>

---

**Common traps:**
- Forgetting the −2 (network + broadcast) when sizing — `/24` holds 254 hosts, not 256
- Non-contiguous masks (`255.0.255.0`) — invalid; 1-bits must be a single left run
- Mixing notations: writing `192.168.1.0/255.255.255.0` instead of `/24`
- Gateway outside the subnet — the single most common "no Internet" misconfiguration
- Overlapping subnets in static routes — longest-prefix match picks, but ambiguity means someone mis-designed

---

**Takeaway:** A subnet mask is 1s-for-network, 0s-for-host — AND it with any address and the network (and the routing decision) falls out.


**Up:** [[IP Basics_Index]]
