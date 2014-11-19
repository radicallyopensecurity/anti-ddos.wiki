These are the specific engines that can be registered in the [[Event Subsystem]].

## Input

### Netflow Collection Engine

- config: router connection settings
- input: None
- state: maybe, last fetched data
- output: flow-events

(maybe add one layer, raw-netflow-events -> generic flow events)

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
