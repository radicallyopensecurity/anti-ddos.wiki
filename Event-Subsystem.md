# Event Subsystem Introduction

A large portion of the work involved in our anti-DDoS appliance can be thought of in the context of event processing. Collection modules generates events from outside sources, which can be aggregated, filtered or manipulated by a number of internal modules, then queried by outside modules.

The challenges involved in designing this system are:
- there can be many logical layers involved
- the number of events can be massive and processing expensive
- data can arrive out-of-order
- various levels of aggregations must be supported
- we eventually desire near real-time analysis
- historical analysis is also very important

The individual modules can be naive, expecting an in-order stream of events and periodic ticks. The global engine will handle snapshotting and replaying to ensure derived events are recreated as needed.

# Core Components

## Event Bus

API:
- put(event)
- update(time-range)
- replay(event-spec) > event-stream
- listen(event-spec)
- register(engine)
- freshness(event-spec) > report on needed updates

## Event Repository

The repository does not do any processing, so it's used by the "Event Bus" and external clients preferring only cached results.

- replay(event-spec) > event-stream
- store(event-spec, events)
    - atomically stores/replaces events from this source and time-range

- inputs: all events
- outputs: all events

# Types

## Event Spec

Fields:
- type
- source
- time-range

## Event Engine

The input and output specs will allow the bus to calculate dependencies.

Fields:
- inputs: (type, ...)
- outputs: (type, ...)

Methods:
- tick()