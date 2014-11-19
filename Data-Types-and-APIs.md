## Common APIs

- Component Bus API: register/deregister/send-msg/recv-msg
- Event API: listen/broadcast/replay>EventStream
- Repository API: store(type, TimeRange, data)/fetch(type, TimeRange)>Datums
- Collector API: init(config)/connect/disconnect/next>Datum
- Datum API: get-metadata/get-flows

## Data Types

- FlowQuery: TimeRange, source(network/port-range), dest(network/port-range)
- TimeRange: start-time, end-time
- Flow: FlowSpec, Packets, Bytes
- FlowSpec: proto, source(IP/port), dest(IP/port), icmp(type/code)
- Event: type, TimeRange