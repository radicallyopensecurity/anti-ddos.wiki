# Intro

This is a living draft of the architecture design for a DDOS detection and mitigation appliance.

# Project Name

For now I have used "anti-ddos" as the project name.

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

# High-Level Diagram

How the modules are connected:

Component Bus API: register/deregister/send-msg/recv-msg
Event API: listen/broadcast/replay>EventStream
Repository API: store(type, TimeRange, data)/fetch(type, TimeRange)>Datums
Collector API: init(config)/connect/disconnect/next>Datum
Datum API: get-metadata/get-flows

# Detailed Components

## Detection Engine:

This reads FlowData as it's generated (or re-played) and generates events.

1. init(config)
1. start(DetectionState)
1. process(FlowData)
  # uses the SummaryEngine to aggregate flows
  # creates events (Event-API)
1. ...
1. tick(time) - indicate a lack of new data for some period
1. snapshot() -> DetectionState

type DetectionState: time, counts per-IP, per-port, per-network, etc...

## Evaluation Engine

This reads the event stream and makes decisions about mitigations and generating alarms.

1. init(config)
1. start(EvaluationState)
1. process(Event)
  # creates alarms (Alarm-API)
  # establishes mitigations (Mitigation-API)
1. ...
1. tick(time) - indicate a lack of new data for some period 
1. snapshot() -> EvaluationState

type EventState: time, last-alarmed, current-mitigations, etc...

## Controller Module

API:

Logic:

## Web-UI Module

The service-side web-ui module must expose these AJAX or REST interfaces for client-side graphing and data display.

* get-flows(FlowQuery)
* get-aggregate(FlowQuery, network-size-aggregation, time-aggregation)
** replays flows and uses the SummaryEngine to count data/packets
* get-events(TimeRange)
** replays 

## Data Types

FlowQuery: TimeRange, source(network/port-range), dest(network/port-range)
TimeRange: start-time, end-time
Flow: FlowSpec, Packets, Bytes
FlowSpec: proto, source(IP/port), dest(IP/port), icmp(type/code)
Event: type, TimeRange