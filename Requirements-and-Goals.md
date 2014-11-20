# Intro

This is a early-stage project to build a DDOS detection and mitigation appliance.

# Project Name

For now I have used "anti-ddos" as the project name. To be discussed...

# Tools and Languages

- primary language: python
- packaging: for now, a python distribution. Maybe later, Docker.

# Project Scope

Initially, we must support:

* a webUI for configuration and viewing collected data
* netflow collection and storage
* a packet analysis engine for DDoS-detection
* email alarms

Later, we plan support for:

* sampled packet capture collection
* mitigation setup via an external device

General Requirements:

* the design should be adaptable to a fast reaction time (about 1 second)
* for most components, time is an abstract concept (so attacks can easily be replayed)

# Background

A Distributed Denial-of-Service (DDoS) attack occurs when multiple systems flood the bandwidth or resources of one or more target systems, oftentimes web servers. This attack may originate from one or multiple compromised systems (i.e. a botnet). When a server is overloaded with connections, new connections can no longer be accepted. DDoS attackers oftentimes generate diverse attack traffic patterns and spoof IP sources both of which make it harder both to mitigate and to perform notice and takedowns.

DDoS attacks are an increasingly frequent threat to the uptime of websites, servers, and networks. Practically non-existent in 1999, over the last 15 years DDoS attacks have become a serious and even “trendy” problem facing systems administrators and network operators. The largest DDoS attacks now far exceed the capabilities of most service providers and enterprises to mitigate them.

DDoS attacks are particularly difficult to mitigate due to the extremely high capital costs of attack mitigation services and/or infrastructure, as well as the relative lack of expertise in the problem domain.  We feel that an open-source DDoS mitigation solution will both enable organisations to defend themselves against DDoS (in an affordable fashion), as well as give academic researchers access to a high-speed (10G) SW defined network tap they can perform research on, thus hopefully advancing the state of the art in DDoS detection and mitigation.