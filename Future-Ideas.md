
## Collector Modules

- pcap
- ip reputation
- as reputation
- SPAN/RSPAN/ERSPAN
- VACL Capture 
- Router IP Traffic Export (RITE) 
- Embedded Packet Capture (EPC)
- Firewall Packet Capture
- Juniper: cflow / J-Flow
- NetStream / sFlow / IPFIX
- SNMP

## Alarm Modules

SMS, IRC

## Control Modules

CLI, API

## Mitigation Modules

definition:
- config: device
- input: DDoS begin/end events
- task: establishes mitigations
- state: current-mitigations

types:
- Local Scrubbing engine
- Openflow configuration engine
- netconf router config engine

## Reporting Modules

PDF Reports