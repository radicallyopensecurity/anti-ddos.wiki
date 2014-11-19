
## Core Components

### Event Bus

- generate(event)
- replay(time-range) > event-stream
- listen(event-types)

### Raw Data Repository

API:
- store(type, key, TimeRange, data)
- fetch(type, key, TimeRange) > data

### Controller Module

API:

Logic:

## Collection Modules

### Netflow Collection

- config: router connection settings
- input: None
- state: maybe, last fetched data
- output: flow-events

## Analysis Modules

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

### Email Alarm Engine

This reads the event stream and makes decisions about and generates alarms.

- config: threshold, address, backoff-period
- inputs: event stream
- task: creates email alarms
- state: time, last-alarmed, current-mitigations, etc...

## Interface Modules

### Web-UI Module

The service-side web-ui module must expose these AJAX or REST interfaces for client-side graphing and data display.

AJAX/REST apis:
- get-flows(FlowQuery)
    - replays flows
- get-aggregate(FlowQuery, network-size-aggregation, time-aggregation)
    - replays flows and uses the SummaryEngine to count data/packets
- get-events(TimeRange)
    - replays flows and uses the DetectionEngine to get events

definition:
- depends: FlowEngine, SummaryEngine, DetectionEngine
- state: sessions
