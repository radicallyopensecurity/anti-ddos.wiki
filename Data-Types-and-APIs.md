## Common APIs

### Module API

- init(config)
- restore(state)
- status() > Status
- tick(time) - move the internal clock forward, indicating no new data
- snapshot() > State
- stop()

## Common Data Types

- Datum
-- get-metadata
-- get-flows
- FlowQuery: TimeRange, source(network/port-range), dest(network/port-range)
- TimeRange: start-time, end-time
- Flow: FlowSpec, Packets, Bytes
- FlowSpec: proto, source(IP/port), dest(IP/port), icmp(type/code)
- Event: type, TimeRange