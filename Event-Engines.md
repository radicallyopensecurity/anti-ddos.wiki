These are the specific engines that can be registered in the [[Event Subsystem]].

## Input

### Netflow Collection Engine

- config: router connection settings
- input: None
- state: maybe, last fetched data
- output: flow-events

(maybe add one layer, raw-netflow-events -> generic flow events)

notes:
- In general, a NetFlow generator generates between 1000 and 5000 fps per 1 Gbps of traffic passing through it
- record size (v9) ~ 34 bytes
- traffic: 34-170KB/s = 3-14GB / day
- recommended timers: inactive = 15, active = 60
- [router config instructions](http://www.manageengine.com/products/netflow/help/index.html)

## Analysis

### Summary Engine

- config: time-bucket-size
- input: flow-events
- output: summary-events

type SummaryEvent: time-bucket, counts per-IP, per-port, per-network

### DDoS-Detection Engine

This takes summary events and recognises when a DDoS is occurring.

- input: summary-events
- output: DDOS start/end events
- state: ongoing DDoS events

## Output

### Email Alarm Engine

This reads the event stream and makes decisions about and generates alarms.

- config: threshold, address, backoff-period
- inputs: event stream
- task: creates email alarms
- state: time, last-alarmed, current-mitigations, etc...