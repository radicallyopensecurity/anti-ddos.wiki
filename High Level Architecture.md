# High-Level Diagram

How the modules are connected:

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
