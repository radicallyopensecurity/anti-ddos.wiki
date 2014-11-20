The application is configured by the idea of initialising and configured modules all at once, though one simple YAML file. Only specified modules will be loaded, so it's important to configure dependencies, like one type of database.

### Configuring a module

To configure a module, add a mapping to the top-level mapping. Specify which class to use via the "type" parameter and other settings as required by the module. The `<name>` is not important, except that `<type>` defaults to the same value, which is useful for standard singleton modules.

```yaml
<name>:
  [ type: <registered-name> ]
  <param1>: <value1>
  <param2>: <value2>
  ...
```

for example:

```yaml
database:
  type: sqlite3
  path: /var/lib/anti-ddos.sqlite3
```

### Defaults and implied types

To simplify configuration, there are a number of default types:

Module Name | Default type
------------|------------- 
event-bus   | event-bus
database    | sqlite3

### Modifying the configuration

To reload the configuration, first stop the application. The container will stop each module and save it's state. When the application is restarted, the modules will all resume from where they left off. This is done automatically when editing the configuration via the WebUI.

### Specifying the configuration

Normally the configuration is stored in /etc/anti-ddos.yaml but can be specified on the command-line like:

```sh
anti-ddos --config ./my-config.yaml
```

### Example bare-bones config

```yaml
event-bus:
  delay: 30s

core-router:
  type: netflow
  host: 1.2.3.4

1m-summary:
  type: summarize
  period: 1m

ddos-detection:
  threshold: low

database:
  type: sqlite3
  path: /var/lib/anti-ddos.sqlite3
```