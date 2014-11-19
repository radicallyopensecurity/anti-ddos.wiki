These are various internal components needed by other components.

## Raw Data Repository

API:
- store(type, key, TimeRange, data)
- fetch(type, key, TimeRange) > data

### SQLite Storage

config: database path
state: None

### PostgreSQL Storage

config: database name, server, password

Note: this requires external setup, so save until a later version
