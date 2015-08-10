## Introductory Background Reading
- [Flow Monitoring Explained](http://eprints.eemcs.utwente.nl/25179/01/tutorial.pdf), Hofstede et al., 2014 - Tutorial describing the ins and outs of setting up a flow monitoring pipeline.
- [Traffic characteristics of common DoS tools](http://www.fi.muni.cz/reports/files/2014/FIMU-RS-2014-02.pdf), Bukac, 2014 - An overview of relevant flow properties and how to use those to detect DDoS attacks.

## Classes of Attacks
- Volume-based / Flood DDoS attacks
- Amplification Attacks
- Application DDoS attacks
- Protocol vulnerability Exploitation
- Low-rate DoS (LDoS) - doesn't require high numbers of packets
- Zero-Day DDoS Attacks - take advantage of new vulnerabilities
- Malformed packets

## The Most Common Attacks
- HTTP Flood (39% in 2012)
    - Slow Attacks
        - tool Slowloris - slowly write perpetually partial HTTP requests
        - slow Read attacks
    - Encrypted SSL DDoS Attacks (tool THC-SSL-DoS)
- SYN Flood (19% in 2012) - spoofed SYN packets
- UDP Flood (15% in 2012)
    - spoofed UDP messages to random ports, requiring ICMP replies
    - NTP reflection
    - Snork Attack Flows - from port 7, 19 or 135 to port 135, Windows NT RPC Service
    - Echo Request Broadcasts - UDP packet to port 7 (echo) on a Broadcast IP
    - UDP Echo-Chargen - UDP Flows between port 7/Echo and port 19/Chargen, either direction
    - fragmented UDP messages
- ICMP Flood (13% in 2012) - spoofed echo request
    - ICMP Request Broadcasts - Echo Request, Timestamp, Info Request, or Address Mask Request to Broadcast IP
    - ICMP Protocol Unreachables - 770/Protocol Unreachable, causes active TCP connections to be dropped
    - ICMP Source Quench Flows - 1024/Source Quench. Out dated, could limit the bandwidth of a router or host
    - Smurf Attacks - spoof victim’s source IP and send ICMP echo request to third-parties
- DNS (3% in 2012)
    - DNS [Open Resolver](http://openresolverproject.org) Amplification - spoof target’s source IP
    - DNS Attacks - with large EDNS replies LDoS
- SMTP (2% in 2012)
- SIP INVITE Flood (0.5% in 2012)
- BGP (detected by Cisco's TAD)
- Teardrop Attacks - TCP packets with overlapping, over-sized payloads causing deficiencies in old TCP stacks to crash
- Land Attack Flows - Flows with the same Src IP & Dst IP. Causes the target machine to reply to itself continuously

## Popular Attack Tools
- Metasploit Framework (MSF)
- Low Orbit Ion Cannon
    - many connections in a short time on UDP port 80 from many IPs
    - TCP with ACK & packets of size 1448
    - specific malformed GET requests
    - un-spoofed source IPs
- High Orbit Ion Canon
- Net Flood: ICMP (reply/request/any), UDP, TCP

## Detection Methods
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
- [Snort rules](https://github.com/eldondev/Snort/blob/master/rules/ddos.rules)
- Apache’s mod_evasive - request thresholds
- http server 503 errors or slow responses
- [D-WARD](http://fmg-www.cs.ucla.edu/ddos/) (unfeasible source based detection)
- statistical, for example maintaining latest rates and exponential moving averages (baselines) of bytes and packets
- soft computing methods (neural networks, radial basis functions, genetic algorithms)

## Mitigation Strategies
- Remotely triggered black hole (RTBH)
- resetting invalid TCP connections
- Tightening Connection Limits and Timeouts
- block CnC traffic to compromised internal hosts
- redirect traffic (via upstream BGP) to scrubbing center

## References
- [Cisco DDOS Guide](http://www.cisco.com/web/about/security/intelligence/guide_ddos_defense.html)
- [LOIC (Low Orbit Ion Cannon) DDoS/DoS Analysis](http://blog.spiderlabs.com/2011/01/loic-ddos-analysis-and-detection.html)
- [Cisco's Cyber threat defence Design Guide](http://www.cisco.com/c/dam/en/us/solutions/collateral/enterprise-networks/threat-defense/cyber_threat_defense_design_guide.pdf) (Lanscape StealthWatch configuration)
- [attack types](http://www.manageengine.com/products/netflow/problem-class-catalogue.html)
- [Detecting Distributed Denial of Service Attacks: Methods, Tools and Future Directions](http://www.cs.uccs.edu/~jkalita/papers/2013/BhuyanMonowarComputerJournal2013.pdf), 2013 paper
- [DDoS Detection and Alerting](http://homepages.staff.os3.nl/~delaat/rp/2013-2014/p47/report.pdf), 2013 master's thesis using NfSen from UvA
- [The Network Data Handling War: MySQL vs. NfDump](http://wwwhome.cs.utwente.nl/~sperottoa/papers/2010/eunice2010.pdf)
- [Netflow cookbook](https://code.google.com/p/renisac/wiki/Netflow_Cookbookv1)

## Related Commercial Products
- Prolexic Technologies: DoS and DDoS Protection
- AT&T Internet Protect: Distributed Denial of Service Defense
- Verizon: DoS Defense Services
- Arbor Networks: Pravail Availability Protection System (APS)
- [Arbor Peakflow SP](http://50.77.26.114/WWTECSM/attachments/1094/arbor-peakflow-sp-collector-platform.pdf), [User Guide] (http://www.techtronicssolution.com/blog/?p=1086)
    - uses per-network attack duration with bps & pps thresholds
    - or auto-rate calculation with floors, percentiles and scaling parameters
    - or complex fingerprints, both FCAP and Arbor’s Active Threat Feed (ATF)
- Cisco Cyber Threat Defense Solution
- [Manage Engine Netflow Analyser](http://www.manageengine.com/products/netflow/)
- Cisco Traffic Anomaly Detector (TAD)
- [Open Daylight Defense4All](https://wiki.opendaylight.org/view/Defense4All:User_Guide) (FOSS)
- [A list of tools, mostly commercial](http://www.switch.ch/network/projects/completed/TF-NGN/floma/software.html)

## FOSS Netflow Analysis Tools

- Free but many obsolete tools: http://www.networkuptime.com/tools/netflow/
- SiLK - comprehensive analysis of flow data
  - http://tools.netsa.cert.org/silk/docs.html
  - http://sourceforge.net/projects/flowviewer/
- NFQL http://nfql.vaibhavbajpai.com
- Flow Collector https://code.google.com/p/flowd/
- GPL Commercial netflow collectors and appliance http://www.ntop.org
- Netflow record generators
  - http://fprobe.sourceforge.net
  - softflowd
  - pfflowd


## nfsen Plugins

see http://nfsen.sourceforge.net/PluginGuide/plugin-guide.html

list of plugins:
- http://sourceforge.net/projects/nfsight/ (2014)
- http://sourceforge.net/projects/surfmap/ (2014, can run standalone)
- https://github.com/SSHCure/SSHCure (2014)
- http://sourceforge.net/projects/hoststats/ (2014)
- http://sourceforge.net/projects/flowdoh/ (2013)
- http://www.muni.cz/ics/services/csirt/tools/rdpmonitor (2013)
- http://www.muni.cz/ics/services/csirt/tools/sshmonitor (2013)
- http://www.muni.cz/ics/services/csirt/tools/honeyscan (2012)
- http://www.ccieflyer.com/2010-01-JasonRowley.php (2010, DDoS Detector)
- http://sourceforge.net/projects/nfsen-plugins/files/ (2008) events, events-mail, botnet

Backend Perl API Summary
- init
- run: profile / profilegroup / timeslot
- NfProfile API, ProfilePath / ReadProfile
- NfConf API, Pluginconf
- reads nfdump files itself
- condition: alert / alert file (flows) / timeslot
- alert: alert / timeslow
- Nfcomm API

Frontend PHP API Summary
- ParseInput($id)
- Run($id)
- SetMessage, $_SESSION, ParseForm
- nfsenutil API (backend channel)
