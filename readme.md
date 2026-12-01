---
title: "Multi-WAN Home Internet"
owner: "Sarada Mohapatra"
creation-date: 2026-11-30
---
# Inexpensive Highly Available Home Internet using 2 or more Internet Service Providers.
## Why use more than 1 ISP? 

After many years of reliable service, Xfinity Internet Service began having sporadic outages in fall 2023. I first considered switching to a competing cable Internet service provider called Astound, but chose to subscribe to both providers for greater reliability because many affordable multi-WAN routers were available.

In the 3 years since, I have experienced no Internet outages. Although I was fortunate to reside in Naperville, Illinois, which is one of the few communities with 2 cable Internet Service Provider(ISP)s, I describe my experience and considerations for an inexpensive multi-WAN home Internet setup. Many more homes now have access to more than one ISP, with the introduction of Starlink, 5G wireless, and wider availability of commercial fiber Internet.

While my actual experience has been great with no outages in 3 years; statistically, a service that may be down for an hour or two a few times a year, totaling 8 hours of outage per year, can be considered [99.9% or 3 nines available](https://en.wikipedia.org/wiki/High_availability).

When using 2 ISPs, both must be unavailable at the same time for Internet connectivity to be lost.

- Individual ISP unavailability: 0.001
- Combined unavailability: $0.001 \times 0.001 = 0.000001$

Availability = 1 - (1 - 0.999)^2 = 99.9999\% (six nines with expected annual downtime of 31.54 seconds)

A third ISP—with an associated monthly recurring expense—will provide nine nines of Internet uptime (expected annual downtime < 1 second), which is likely not cost-beneficial for most. I chose a one-time investment in an inexpensive APC power protector (~$100) and a cold ER605 spare as better value.

## Two ISP Home Network

![2 ISP Home Network](resources/multiwan-network-diagram-with-deco.png)

## Multi-WAN Router: TP-Link ER605 (Less than $60)

The TP-Link ER605 multi-WAN router uses active ISPs simultaneously, splitting new Internet sessions/conversations. In 2024, I had a 300MB connection from Astound and a 1GB connection from Xfinity, so the router attempted to distribute new sessions at a 10:3 ratio. I now have 1GB download service from both, so the total traffic is comparable.
![WAN Status IPv4](resources/multiwan-2wan-ipv4-status.png)

### Load Balancer
![Load Balancing](resources/multiwan-load-balancer-settings.png)

## Solution to possible problem if you connect to work using VPN/Remote Access

If you experience issues with work applications (although you may not if your workplace uses cloud applications and security solutions like Zscaler, and you enable “Application Optimized Routing” for the load balancer as shown above), the following steps will ensure that all your work-related sessions use only one ISP when both ISPs are available.
1. Reserve an IP address for your work laptop or computer so it always has the same address.
2. Create a Policy-Based Route to direct all traffic from that IP address through one specific WAN/ISP. See PBR #1 below. Policy-based routing is an impressive feature in a low-cost router; in the mid-2000s, it was available only on very high-end Cisco routers.
![Policy Based Routing](resources/multiwan-policy-based-routing-examples.png)

## Observability (optional)

After much frustration with free apps, the best monitoring setup for me has been Server Monitor Pro/Plus (~$4.99) running on a dedicated ad-supported Fire Tablet 10 purchased on a past Prime Day (Sorry, Amazon decided to exit discount Tablet market in October 2026, so you would have to research on your own!)

Every ISP maintains or provides a DNS server for its customers. Server Monitor pings those servers every minute, 24/7, and if there is no response, can conclude that the service may be down. Note that we need to set up routes (see PBR #2 and #3; they are traditional routes by IP destination) to ensure the Xfinity pings always use the Xfinity service and the Astound pings always use the Astound service.

### Dashboard

![Observability - Dashboard](resources/multiwan-observability-dashboard.png)

### History

![Observability - History](resources/multiwan-observability-history.png)

## Secondary Pros/Cons of (practically) Always-On Internet

### Pros

- Flexibility to start or end Internet service. (I admit to canceling a service to get a “new customer” rate.)
- Low-friction way to test new technology offerings like Starlink.

### Cons

- The New York Times' algorithms seem to ask for subscriber verification more often. I suspect the server sees Windows browser clients from two different IP addresses and concludes that the account is being shared.


