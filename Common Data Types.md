## Common Data Types

- Datum
-- get-metadata
-- get-flows
- FlowQuery: TimeRange, source(network/port-range), dest(network/port-range)
- TimeRange: start-time, end-time
- Flow: FlowSpec, Packets, Bytes
- FlowSpec: proto, source(IP/port), dest(IP/port), icmp(type/code)
- Event: type, TimeRange