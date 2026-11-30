# Context

After many years of reliable service, Xfinity Internet Service began having sporadic outages in fall 2023. I first considered switching to a competing cable Internet service provider called Astound, but chose to subscribe to both providers for greater reliability because many affordable multi-WAN routers were available.

In the 3 years since, I have experienced no Internet outages. Although I was fortunate to reside in Naperville, Illinois, which is one of the rare communities with 2 cable Internet providers, I describe my experience and considerations for an inexpensive multi-WAN home Internet setup. Many more homes now have access to more than one Internet service provider (ISP), with the introduction of Starlink, 5G wireless, and wider availability of commercial fiber Internet.

# Multi-WAN Router: TP-Link ER605 (Approximately $60)

My actual experience has been great, with no outages in 3 years. Statistically, a service that may be down for an hour or two a few times a year, totaling 8 hours of outage per year, can be considered [99.9% available](https://en.wikipedia.org/wiki/High_availability).

Both ISPs must be unavailable simultaneously for Internet connectivity to be lost.

- Individual ISP unavailability: 0.001
- Combined unavailability: $0.001 \times 0.001 = 0.000001$

$$
A = 1 - (1 - 0.999)^2 = 99.9999\%
$$