These are various internal components needed by other components.

## Raw Data Repository

API:
- store(type, key, TimeRange, data)
- fetch(type, key, TimeRange) > data

### SQLite Storage

- config: database path
- state: None

### PostgreSQL Storage

- config: database name, server, password

Note: this requires external setup, so save until a later version

## Snapshot storage

- store(snapshot)
- load_latest(module-spec)
- list()

type Snapshot: module-spec, time, state

type Module-Spec: module-name, module-config
