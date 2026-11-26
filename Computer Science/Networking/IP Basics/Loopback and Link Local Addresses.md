# Loopback & Link-Local Addresses

**Loopback** addresses route a packet straight back to the sending host (for self-talk and testing); **link-local** addresses let hosts on one cable/Wi-Fi chat with no router, no DHCP, no configuration at all.

**The Intuition:** Loopback is talking to yourself in your head — the words never leave. Link-local is shouting across the room — everyone present hears you, but nobody outside the room can.

## Loopback: the host phones itself

```text
IPv4:  127.0.0.0/8     (127.0.0.1 is the conventional one; the whole /8 loops back)
IPv6:  ::1/128         (exactly one address)
```

- Packets to loopback never touch a NIC — the OS short-circuits them internally.
- Uses: dev servers (`localhost:3000`), health checks, IPC between local processes, testing a network stack with the cable unplugged (ping `127.0.0.1` — if it fails, TCP/IP itself is broken).
- `localhost` normally resolves here (plus `::1` on dual-stack).

## Link-local: networking with zero infrastructure

```text
IPv4:  169.254.0.0/16   (APIPA — auto-assigned when DHCP fails)
IPv6:  fe80::/10        (every v6 interface has one, always)
```

Properties: valid **only on the local link**, never routed, never forwarded. Two laptops with an Ethernet cable between them and nothing else will self-assign link-locals and `ping` each other — no router involved.

- **APIPA** (`169.254.x.x` on your machine) is a *symptom*: it means "DHCP gave me nothing." Don't "fix" it by keeping it — fix DHCP/the cable.
- IPv6 `fe80::` addresses are *by design*: required for neighbour discovery and SLAAC (see [[IPv6]]), present even on fully-configured hosts. They need a zone ID to use: `ping fe80::1%eth0`.

## The other special locals (don't confuse them)

```text
0.0.0.0/0 (IPv4) / ::/0 (IPv6)     "anywhere" — the default route; as a *bind*
                                    address it means "listen on all interfaces"
255.255.255.255                     limited broadcast — this link only, never routed
```

The classic Docker footgun: a server bound to `127.0.0.1` inside a container is reachable only *from inside that container* — bind `0.0.0.0` to accept traffic from other hosts. (Raw Node servers hit this too — see `server.listen(port, '0.0.0.0')` in [[HTTP Servers and the Request Lifecycle]].)

---

## Practice (try before peeking)

1. `ping 127.0.0.1` works with the Wi-Fi off and the cable out. Why?
2. Your PC shows `169.254.13.7`. Can you browse the web? What's the actual problem?
3. A containerised API is unreachable from your laptop although the port is published. The logs say `listening on 127.0.0.1:3000`. Diagnose.

<details><summary>Answers</summary>

1. Loopback never leaves the host — the OS loops the packet internally at the network layer. No interface, cable, or driver is involved, so physical connectivity is irrelevant.
2. No — `169.254.0.0/16` is link-local: unroutable, so no gateway and no Internet. The problem is upstream: DHCP silent (server down? cable/VLAN issue?). Fix that; the APIPA address will be replaced by a real lease.
3. The process bound loopback *inside its own network namespace* — from the container's view, `127.0.0.1` is itself, not your laptop. Rebind to `0.0.0.0` (all interfaces) so the published port can deliver into it.

</details>

---

**Common traps:**
- Binding `127.0.0.1` when you mean "reachable from the LAN" — you want `0.0.0.0` (all interfaces) or the LAN address
- Pinging `fe80::x` without `%interface` — link-locals are ambiguous across interfaces, so the OS refuses
- Treating APIPA as a valid config — it's a distress signal, not an address plan
- Assuming `localhost` == `127.0.0.1` always — on dual-stack it may resolve to `::1` first; v4-only code binding `127.0.0.1` then misses v6-localhost clients

---

**Takeaway:** Loopback (`127.0.0.1`, `::1`) is the host talking to itself; link-local (`169.254/16`, `fe80::/10`) is the link talking with no router — neither ever crosses to another network.


**Up:** [[IP Basics_Index]]
