## Intro

![Architecture](https://cacoo.com/diagrams/htovVqh3jzBcM490-74E79.png)

edit link: https://cacoo.com/diagrams/htovVqh3jzBcM490

## Core System

We use a modular architecture where the different modules can communicate via a messaging bus and well-defined interfaces. This allows easy testing, scaling and extensibility. The global configuration system connects this modules.

When the system starts it initialising all modules based on their configuration
Although the configuration is flat but logically you can think of them as several subsystems.

## Event System

A large portion of the logic is dedicated to event processing. As events are generated, the event bus module ensures the derived events are created in real-time or as needed for historical processing. Using snapshotting and simple dependency analysis, the individual engines can stay simple and naive.

[[Event Engines]] are a type of module that generates or processes events, include:

- collection engine (generating netflow events)
- summarising engines (generating periodic events)
- detection engines (generating attacks stop/start events)
- output engines (like sending email alarms)

All the types of events are stored in event repository, which uses a raw-data storage module internally and exposes a query interface.