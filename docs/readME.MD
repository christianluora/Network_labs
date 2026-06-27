# Advanced BGP ISP Lab – Design Notes and Lessons Learned

## Overview

This project documents an advanced Border Gateway Protocol (BGP) laboratory built to move beyond basic BGP neighbor establishment into real ISP routing policy implementation.

Unlike traditional certification labs that focus primarily on configuration syntax, this project emphasizes **how Internet Service Providers design, implement, troubleshoot, and scale BGP networks**.

The lab combines multiple advanced topics including route filtering, path manipulation, route reflectors, communities, conditional advertisement, and policy-based routing decisions.

---

# Topology Overview

The original topology consisted of four autonomous systems.

```text
                    AS65400
                 Transit ISP
                      |
                    eBGP
                      |
                EDGE Router
                 AS65300
                      |
        ----------------------------
        |                          |
      RR1                        RR2
        |                          |
        ----------------------------
                      |
                     PE1
               Provider Edge
                 AS65300
               /            \
             eBGP          eBGP
             /               \
      Customer A         Customer B
        AS65100            AS65200
```

The topology was intentionally designed to resemble a service provider network where customer routes are transported through an ISP before reaching an upstream transit provider.

---

# Objectives

The objectives of this lab were to:

* Build an ISP-style BGP topology.
* Understand the interaction between OSPF and BGP.
* Implement route filtering using Prefix Lists.
* Manipulate routing decisions using Route Maps.
* Filter routes using AS-Path Access Lists.
* Apply Community Tags to customer routes.
* Modify Local Preference using Communities.
* Explore MED-based path selection.
* Implement Conditional Advertisement.
* Understand Route Reflector operation.
* Troubleshoot real BGP control-plane issues.

---

# Phase 1 – BGP Neighbor Establishment

Topics covered:

* eBGP configuration
* Router IDs
* Address Families
* Network statements
* Neighbor activation

### Key Concepts

* eBGP exchanges routes between autonomous systems.
* The `network` command advertises locally known prefixes into BGP.
* The advertised prefix must already exist in the routing table.

---

# Phase 2 – Prefix Filtering

Implemented:

* Prefix Lists
* Route Maps

Example policy:

Accept only customer-owned prefixes.

Reject everything else.

### Key Concepts

* Providers never trust customer advertisements.
* Prefix Lists identify routes.
* Route Maps apply routing policy.
* Filtering protects the ISP from accidental route leaks.

---

# Phase 3 – AS Path Filtering

Implemented:

* AS Path Access Lists
* Regular Expressions

Topics learned:

* Beginning (`^`)
* End (`$`)
* Boundary (`_`)

### Key Concepts

AS-Path filtering allows providers to enforce routing policies based on the sequence of autonomous systems a route has traversed.

---

# Phase 4 – Path Manipulation

Implemented:

* Local Preference
* MED

### Local Preference

Purpose:

Influence outbound traffic selection.

Characteristics:

* Higher value wins.
* Propagated only inside the local AS.

---

### MED

Purpose:

Influence inbound traffic entering the ISP.

Characteristics:

* Lower value wins.
* Compared only between routes learned from the same neighboring AS.

---

# Phase 5 – Community Tagging

Customer A

```
65100:100
```

Customer B

```
65200:200
```

Policies:

Premium customer

↓

Higher Local Preference

Backup customer

↓

Lower Local Preference

### Key Concepts

Communities provide scalable routing policy.

Instead of matching hundreds of prefixes individually, providers classify routes once using communities and make policy decisions based on those tags.

---

# Phase 6 – Conditional Advertisement

Goal

Advertise:

```
172.16.0.0/16
```

Only when

```
8.8.8.0/24
```

is unavailable.

Features explored:

* advertise-map
* exist-map
* non-exist-map

### Key Concepts

Conditional Advertisement allows backup prefixes to be advertised automatically during upstream failures without manual intervention.

---

# Route Reflectors

The ISP network used two Route Reflectors.

Responsibilities:

* Reduce iBGP full-mesh requirements.
* Reflect routing information between clients.
* Scale large BGP deployments.

### Important Lesson

Route Reflectors participate only in the **control plane**.

They exchange routing information.

They do **not** forward user traffic.

---

# OSPF and BGP Interaction

One of the most important lessons learned during the project was the relationship between BGP and OSPF.

BGP selects destinations.

OSPF provides next-hop reachability.

Without IGP reachability, BGP cannot install a route as the best path.

This became one of the primary troubleshooting scenarios during the lab.

---

# Major Troubleshooting Scenarios

Throughout the project several real-world problems were encountered and resolved.

## Route Reflector Clients

Initially only the Provider Edge router was configured as a Route Reflector client.

As a result:

* Routes were not reflected correctly.
* Some prefixes never reached the EDGE router.

---

## Next-Hop Reachability

Customer routes appeared as:

```
(inaccessible)
```

inside the Route Reflector.

Cause:

The next hop learned from eBGP was unreachable through the provider's IGP.

Result:

* No best path selected.
* Routes not reflected.
* Conditional Advertisement failed.

---

## Community Verification

Community values were displayed as decimal numbers rather than the familiar `ASN:VALUE` format.

This required understanding Cisco's internal representation of BGP communities and verifying them with community-specific show commands.

---

## Policy Application

Several troubleshooting exercises focused on understanding:

* Why route-map changes require soft resets.
* Why policies may appear to have zero matches before traffic is processed.
* Why Route Maps behave differently depending on where they are applied.

---

# Limitations of the Original Lab

Although the lab successfully demonstrated advanced BGP concepts, several design limitations became apparent.

## Customer Next-Hop Reachability

Customer-facing subnets were not reachable through OSPF.

This prevented Route Reflectors from resolving customer next hops.

---

## Conditional Advertisement

Conditional Advertisement depends on valid BGP routes.

Since customer routes never became best paths, conditional advertisement could not function as intended.

---

## MED Demonstration

The topology contained only a single upstream provider.

As a result, MED comparison could not be demonstrated in a realistic multi-provider scenario.

---

## Simplified Provider Design

The topology mixed simplified certification concepts with production ISP architecture.

While suitable for learning, it differed from how modern service providers typically build their BGP infrastructure.

---

# Lessons Learned

The biggest lesson from this project was that understanding protocol interaction is more important than memorizing commands.

Key takeaways include:

* BGP relies on the IGP for next-hop reachability.
* Route Reflectors exchange routing information but do not forward packets.
* Route Maps are the foundation of ISP routing policy.
* Communities enable scalable policy implementation.
* Prefix filtering protects providers from accidental route leaks.
* Troubleshooting BGP often requires understanding interactions between multiple protocols rather than focusing on BGP alone.

---

# Future Improvements

The next version of this project will redesign the topology to better resemble a production ISP network.

Planned improvements include:

* Loopback-based iBGP sessions.
* Infrastructure-only OSPF.
* Improved next-hop handling.
* Multiple Provider Edge routers.
* Multiple upstream providers.
* Production-style Route Reflector design.
* Realistic traffic engineering scenarios.
* Advanced BGP policy implementation consistent with service provider best practices.

This redesigned lab will serve as the foundation for a complete ISP Master Lab covering advanced BGP design, policy, troubleshooting, and scalability.
