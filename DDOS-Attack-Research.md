## TODO
- http://www.fi.muni.cz/reports/files/2014/FIMU-RS-2014-02.pdf (unread but looks promising) Traffic characteristics of common DoS tools, 2014

## Attack Taxonomy 

### classes of attacks
- Volume-based / Flood DDoS attacks
- Amplification Attacks
- Application DDoS attacks
- Protocol vulnerability Exploitation
- Malformed packets

### most common attacks
    - HTTP Flood (39% in 2012)
    - SYN Flood (19% in 2012) - spoofed SYN packets
    - UDP Flood (15%) - spoofed UDP messages to random ports, requiring ICMP replies
    - ICMP Flood (13% in 2012) - spoofed echo request
    - DNS (3% in 2012)
        - DNS Open Resolver Amplification - spoof target’s source IP
        - http://openresolverproject.org
        - DNS Attacks - with large EDNS replies- Low-rate DoS (LDoS) attacks
    - SMTP (2% in 2012)
    - SIP INVITE Flood (0.5% in 2012)

### other attacks
- Smurf Attacks - spoof victim’s source IP and send ICMP echo request to third-parties
- Teardrop Attacks - crafted packets with overlapping, over-sized payloads causing deficiencies in old TCP stacks to crash
- Encrypted SSL DDoS Attacks
    - tool THC-SSL-DoS
- Slow Attacks
    - tool Slowloris - send slow perpetually partial HTTP requests
    - Slow Read attacks
- Zero-Day DDoS Attacks - take advantage of new vulnerabilities
- NTP reflection
- Land Attack Flows - Flows with the same Src IP & Dst IP. Causes the target machine to reply to itself continuously
Snork Attack Flows - UDP Flows with Src Port IN (7, 19, 135) and Dst Port IN (135). Indicates denial of service attack against Windows NT RPC Service

### ICMP attacks
- ICMP Request Broadcasts - ICMP Request Flows with Dst Port value IN (2048/Echo Request, 3328/Timestamp Request, 3840/Information Request, 4352/Address Mask Request) sent to a Broadcast/Multicast IP. Indicates possible amplification attack on the Src IP.
- ICMP Protocol Unreachables - ICMP Protocol Unreachable Flows with Dst Port value equals (770/Protocol Unreachable). Can be used to perform a denial of service on active TCP sessions, causing the TCP connection to be dropped.
- ICMP Source Quench Flows - ICMP Source Quench Flows with Dst Port value equals (1024/Source Quench). Out dated, but can be used to attempt a denial of service by limiting the bandwidth of a router or host.

### UDP Application Attacks
Echo Request Broadcasts - UDP Echo Request to Dst Port 7 (Echo) sent to a Broadcast/Multicast IP. Indicates possible amplification attack on the Src IP.
UDP Echo-Chargen Broadcasts - UDP Flows, from Src Port 7/Echo to Dst Port 19/Chargen, sent to a Broadcast/Multicast IP. Indicates possible amplification attack on the Src IP.
UDP Chargen-Echo Broadcasts - UDP Flows, from Src Port 19/Chargen to Dst Port 7/Echo, sent to a Broadcast/Multicast IP. Indicates possible amplification attack on the Src IP.
Excess UDP Echo-Chargen Flows - UDP Flows, from Src Port 7/Echo to Dst Port 19/Chargen, sent to any unicast IP exceeds threshold. Indicates possible amplification attack on the Src IP.
Excess UDP Chargen-Echo Flows - UDP Flows, from Src Port 19/Chargen to Dst Port 7/Echo, sent to any unicast IP exceeds threshold. Indicates possible amplification attack on the Src IP.

generic attack tools
- Metasploit Framework (MSF)
- Low Orbit Ion Cannon
    - many connections in a short time on UDP port 80 from many IPs
    - TCP with ACK & packets of size 1448
    - specific malformed GET requests
    - un-spoofed source IPs
- High Orbit Ion Canon
- Net Flood: ICMP (reply/request/any), UDP, TCP

detection methods:
- manual ACLs
- anomalous bandwidth usage
- anomalous CPU utilization
- anomalous traffic types
- Intrusion Detection System (IDS) devices
- Intrusion Prevention System (IPS) devices
- Unicast Reverse Path Forwarding (uRPF) - invalid source addresses in traffic
- Reputation-Based Blocking
- WatchGuard Reputation Authority
- WebSEO Analytics
- Imperva ThreatRadar
- unmatched ACKs (TCP reflection attacks)
- Snort rules, https://github.com/eldondev/Snort/blob/master/rules/ddos.rules
- Apache’s mod_evasive - request thresholds
- http server 503 errors or slow responses
- http://fmg-www.cs.ucla.edu/ddos/ (D-WARD, unfeasible source based detection)
- statistical
- soft computing methods (neural networks, radial basis functions, genetic algorithms)

## Mitigation strategies
- Remotely triggered black hole (RTBH)
- resetting invalid TCP connections
- Tightening Connection Limits and Timeouts
- block CnC traffic to compromised internal hosts

## netflow notes
- In general, a NetFlow generator generates between 1000 and 5000 fps per 1 Gbps of traffic passing through it
- record size (v9) ~ 34 bytes
- traffic: 34-170KB/s = 3-14GB / day
- recommended timers: inactive = 15, active = 60
- setup instructions: http://www.manageengine.com/products/netflow/help/index.html

## Alternatives to netflow
- SPAN/RSPAN/ERSPAN
- VACL Capture 
- Router IP Traffic Export (RITE) 
- Embedded Packet Capture (EPC)
- Firewall Packet Capture

## references
- http://www.cisco.com/web/about/security/intelligence/guide_ddos_defense.html#_Toc374453042
- http://blog.spiderlabs.com/2011/01/loic-ddos-analysis-and-detection.html
- http://www.cisco.com/c/dam/en/us/solutions/collateral/enterprise-networks/threat-defense/cyber_threat_defense_design_guide.pdf (net flow configuration on cisco’s and Landscape StealthWatch configuration)
- http://www.cs.uccs.edu/~jkalita/papers/2013/BhuyanMonowarComputerJournal2013.pdf (Detecting Distributed Denial of Service Attacks: Methods, Tools and Future Directions)
- attack types: http://www.manageengine.com/products/netflow/problem-class-catalogue.html
http://homepages.staff.os3.nl/~delaat/rp/2013-2014/p47/report.pdf (DDoS Detection and Alerting, with NfSen, UvA)

## related products
- Prolexic Technologies: DoS and DDoS Protection
- AT&T Internet Protect: Distributed Denial of Service Defense
- Verizon: DoS Defense Services
- Arbor Networks: Pravail Availability Protection System (APS)
- Cisco Cyber Threat Defense Solution
- http://www.manageengine.com/products/netflow/
- Cisco Traffic Anomaly Detector (TAD)