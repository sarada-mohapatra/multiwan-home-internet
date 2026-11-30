# Context (Why use 2 Internet Service Providers)

After many years of reliable service, Xfinity Internet Service began having sporadic outages in fall 2023. I first considered switching to a competing cable Internet service provider called Astound, but chose to subscribe to both providers for greater reliability because many affordable multi-WAN routers were available.

In the 3 years since, I have experienced no Internet outages. Although I was fortunate to reside in Naperville, Illinois, which is one of the few communities with 2 cable Internet Service Provider(ISP)s, I describe my experience and considerations for an inexpensive multi-WAN home Internet setup. Many more homes now have access to more than one ISP, with the introduction of Starlink, 5G wireless, and wider availability of commercial fiber Internet.

While my actual experience has been great with no outages in 3 years; statistically, a service that may be down for an hour or two a few times a year, totaling 8 hours of outage per year, can be considered [99.9% or 3 nines available](https://en.wikipedia.org/wiki/High_availability).

When using 2 ISPs, both must be unavailable at the same time for Internet connectivity to be lost.

- Individual ISP unavailability: 0.001
- Combined unavailability: $0.001 \times 0.001 = 0.000001$

Availability = 1 - (1 - 0.999)^2 = 99.9999\% (six nines with expected annual downtime of 31.54 seconds)

A third ISP - with associated monthly recurring exense - will provide nine nines uptime for Internet (expected annual downtime < 1 second), liklely is not cost benefical for most. I chose onetime investment in an inexpensive APC power protection (~$100) for network devices and a cold ER605 spare as better value. 

## Two ISP Home Network

![2 ISP Home Network](resources/multiwan-network-diagram-with-deco.png)

## Multi-WAN Router: TP-Link ER605 (Less than $60)

TP-link ER605 multi-WAN router utilizes active ISPs simultaneously, splitting new internet sessions/conversations. In 2024, I had 300MB connection from Asound and 1GB connection from Xfinity. So router attempted to distribute new sessions to keep ratio 10:3; I now have 1GB download service from both, so the total traffic is comparable. 
![WAN Status IPv4](resources/multiwan-2wan-ipv4-status.png)

### Load Balancer
![Load Balancing](resources/multiwan-load-balancer-settings.png)

## Solution to possible problem if you connect to work using VPN/Remote Access

If you experience issues with work applications (chances are your would not experience any if your workplace uses cloud applications and cloud security solutions like Zscaler and you check 'Application Optimized Routing' for Load Balancer as shown above), following steps would ensure that all you work related sessions utilize only one ISP when both ISPs are up. 
1. Reserve assigned IP address to work laptop/computer to it always has same IP address. 
2. Create a Policy Based Route to direct all traffic originating from that specific IP address to use one specific WAN/ISP. See PBR#1 route below. PBR is a an impressive feature in a low cost router, it was only available in very highend Cisco routers in mid-2000s. 
![Policy Based Routing](resources/multiwan-policy-based-routing-examples.png)

## Observability (optional)

After much frustration with free apps, the best monitoring setup for me has been Server Monitor Pro/Plus (~$4.99) running on a dedicated ad-supported Fire Tablet 10 purchased on a Prime Day (Sorry, Amazon decided to exit Tablet market in October 2026, so you would have to research on your own!)

Every ISP maintains/provides a DNS server for it's customers. Server monitor pings those every minute 24X7 and if no response,  can conclude the service is down. Note that we need to setup routes (see PBR#2 and 3- they really are old fashioned routing by IP destination) to ensure the Xifinity pings always use Xfinity service and Astound Pings always use Astound service.

### Dashboard

![Observability - Dashboard](resources/multiwan-observability-dashboard.png)

### History

![Observability - History](resources/multiwan-observability-history.png)
