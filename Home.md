# anti-ddos Home

This page is an overview of the documentation.

## Terminology

- Module: a loadable, configurable component in this modular architecture
- Event: a thing at a specific time (and duration)
- Engine: a event-processing module

## [[Requirements and Goals]]

anti-ddos is a DDoS (Distributed Denial of Service) detection and mitigation appliance. This document has more details and background.

## Core System

We use a modular architecture where the different modules can communicate via a messaging bus and well-defined interfaces. This allows easy testing, scaling and extensibility. The global configuration system connects this modules.

When the system starts it initialising all modules based on their configuration
Although the configuration is flat but logically you can think of them as several subsystems.

For details see:
- [[Module Subsystem]] - understand how modules fit in the container and communicate
- [[Configuration]] - a simple YAML file based that initiates modules

## [[Event Subsystem]]

A large portion of the logic is dedicated to event processing. As events are generated, the event bus module ensures the derived events are created in real-time or as needed for historical processing. Using snapshotting and simple dependency analysis, the individual engines can stay simple and naive.

[[Event Engines]] are a type of module that generates or processes events, include:

- collection engine (generating netflow events)
- summarising engines (generating periodic events)
- detection engines (generating attacks stop/start events)
- output engines (like sending email alarms)

All the types of events are stored in event repository, which uses a raw-data storage module internally and exposes a query interface.

## Other Components

- [[Interface Components]] - ways to interact with the user, like WebUIs and CLIs
- [[Utility Components]] - notes about internal systems
    - low-level storage
    - logging system
    - module snapshotting system
- [[Common Data Types]] - that are used throughout

## [[Future Ideas]]

Small notes about possible future improvements.

## Contact

- **Home**: https://github.com/radicallyopensecurity/anti-ddos
- **Email**: devin@radicallyopensecurity.com
- **IRC**: (ask for information)