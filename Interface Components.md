These are components that interact with the user.

## Web-UI Controller Module

AJAX/REST APIs:
- reloadConfig()
- getConfig() -> value
- setConfig(value)
- getModuleStatus() -> report on module statues

## Web-UI Reporting Module

The service-side web-ui module must expose these AJAX or REST interfaces for client-side graphing and data display.

AJAX/REST apis:
- get-flows(FlowQuery)
    - replays flow events
- get-aggregate(FlowQuery, network-size-aggregation, time-aggregation)
    - replays summary events
- get-events(TimeRange)
    - replays detection events

definition:
- depends: [[Event Subsystem]], FlowEngine, SummaryEngine, DetectionEngine
- state: sessions
