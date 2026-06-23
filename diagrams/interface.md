# OSPF Multiarea Lab — Interface & Address Plan

## Router Roles

| Router | Role | Areas |
|--------|------|-------|
| R1 | ABR | Area 0 / Area 1 / Area 3 |
| R2 | ABR | Area 0 / Area 2 |
| R3 | Internal Router | Area 1 |
| R4 | ASBR | Area 1 |
| R5 | Internal Router | Area 2 |
| R6 | Internal Router | Area 2 |
| R7 | Internal Router | Area 3 (Stub) |

---

## Segment & IP Address Table

### Area 0 — Backbone

| Segment | Prefix | Router A | Interface | IP Address | Router B | Interface | IP Address |
|---------|--------|----------|-----------|------------|----------|-----------|------------|
| R1–R2 backbone link | 10.0.0.0/30 | R1 | f0/0 | 10.0.0.1/30 | R2 | f0/0 | 10.0.0.2/30 |

---

### Area 1 — Regular Area

| Segment | Prefix | Router A | Interface | IP Address | Router B | Interface | IP Address |
|---------|--------|----------|-----------|------------|----------|-----------|------------|
| R1–R3 link | 10.1.0.0/30 | R1 | f0/0 | 10.1.0.1/30 | R3 | f1/0 | 10.1.0.2/30 |
| R3–R4 link | 10.1.1.0/30 | R3 | f1/0 | 10.1.1.1/30 | R4 | f0/0 | 10.1.1.2/30 |

#### Area 1 Loopbacks

| Router | Interface | IP Address | Purpose |
|--------|-----------|------------|---------|
| R3 | Lo0 | 192.168.1.0/24 | Host subnet — summarized at ABR |
| R4 | Lo0 | 192.168.2.0/24 | Host subnet — summarized at ABR |

#### Area 1 Summary Route (configured on R1 as ABR)
```
area 1 range 192.168.0.0 255.255.0.0
```

---

### Area 2 — Regular Area

| Segment | Prefix | Router A | Interface | IP Address | Router B | Interface | IP Address |
|---------|--------|----------|-----------|------------|----------|-----------|------------|
| R2–R5 link | 10.2.0.0/30 | R2 | f1/0 | 10.2.0.1/30 | R5 | f0/0| 10.2.0.2/30 |

#### Area 2 Loopbacks

| Router | Interface | IP Address | Purpose |
|--------|-----------|------------|---------|
| R5 | Lo0 | 172.16.1.0/24 | Host subnet — summarized at ABR |
| R6 | Lo0 | 172.16.2.0/24 | Host subnet — summarized at ABR |

#### Area 2 Summary Route (configured on R2 as ABR)
```
area 2 range 172.16.0.0 255.255.0.0
```

---

### Area 3 — Stub Area

| Segment | Prefix | Router A | Interface | IP Address | Router B | Interface | IP Address |
|---------|--------|----------|-----------|------------|----------|-----------|------------|
| R1–R_ABR3 link | 10.3.0.0/30 | R1 | f1/1 | 10.3.0.1/30 | R_ABR3 | f0/0| 10.3.0.2/30 |

#### Area 3 Loopbacks

| Router | Interface | IP Address | Purpose |
|--------|-----------|------------|---------|
| R7 | Lo0 | 10.10.0.0/24 | Stub area host subnet |

#### Stub Area Note
> Area 3 is configured as a **stub area** — external LSAs (Type 5) are blocked.
> A default route is injected by R1 (ABR) into Area 3 instead.

```
! On R1 and R_ABR3
area 3 stub

! On R1 to inject default
area 3 stub no-summary   ! optional — makes it a totally stubby area
```

---

### External Route (ASBR Redistribution)

| Prefix | Source | Redistributed By | Type | Notes |
|--------|--------|-----------------|------|-------|
| 203.0.113.0/24 | External | R4 (ASBR) | E2 | Redistributed into OSPF from external source |

#### Redistribution config on R4
```
redistribute static subnets   ! or connected/bgp depending on source
```

---

## Full Address Summary

| Segment | Prefix | Area | Notes |
|---------|--------|------|-------|
| R1–R2 | 10.0.0.0/30 | 0 | Core backbone transit |
| R1–R3 | 10.1.0.0/30 | 1 | ABR to internal router |
| R3–R4 | 10.1.1.0/30 | 1 | Internal Area 1 |
| R3 loopback | 192.168.1.0/24 | 1 | Host subnet to summarize |
| R4 loopback | 192.168.2.0/24 | 1 | Host subnet to summarize |
| R2–R5 | 10.2.0.0/30 | 2 | ABR to internal router |
| R5 loopback | 172.16.1.0/24 | 2 | Host subnet to summarize |
| R6 loopback | 172.16.2.0/24 | 2 | Host subnet to summarize |
| R1–R_ABR3 | 10.3.0.0/30 | 3 | Into stub area |
| R7 loopback | 10.10.0.0/24 | 3 | Stub area host |
| External (R4 ASBR) | 203.0.113.0/24 | N/A | Redistributed into OSPF |
