---
date: 2026-09-21
type: section-index
tags:
  - cs
  - networking
  - index
---

# Networking — Sub-Vault Index

Sub-vault entry point for the **Networking** section of Computer Science. Five clusters, read bottom-up: addresses → routes → translation → web semantics → delivery at scale.

## Clusters

| # | Cluster | Index | Notes | Focus |
|---|---------|-------|-------|-------|
| 1 | IP Basics | [[IP Basics/IP Basics_Index]] | 7 | IPv4/IPv6, addressing, masks, CIDR, public/private, loopback |
| 2 | Routing | [[Routing/Routing_Index]] | 7 | Decisions, tables, gateway, static/dynamic, packet walk, OSPF/BGP |
| 3 | NAT | [[NAT/NAT_Index]] | 6 | SNAT, DNAT, PAT, why-NAT, port forwarding, inbound/outbound |
| 4 | HTTP | [[HTTP/HTTP_Index]] | 14 | Request/response, H1.1 → H2 → H3, QUIC, headers/cookies, caching, multiplexing, status, negotiation, idempotency, methods |
| 5 | CDN | [[CDN/CDN_Index]] | 8 | Edge/origin, caching, invalidation, cache-control, reverse proxies, static/dynamic, request flow |

**Total:** 42 notes + 5 cluster indexes + this hub

## Learning Path

Read `[[IP Basics_Index]]` → `[[Routing_Index]]` → `[[NAT_Index]]` → `[[HTTP_Index]]` → `[[CDN_Index]]` in order — each cluster lists its own prerequisites and next step. The HTTP cluster pairs with Node's `[[HTTP Servers and the Request Lifecycle]]`; `[[HTTP Cookies]]` is disambiguated from Node's `[[Cookies]]`.

**AI Context:** This file is the entry point for Networking notes. It maps the five clusters, states the learning path, and links every cluster index. Use it to navigate or to check coverage before adding material.

---

**Up:** [[Computer-Science_Index]]
