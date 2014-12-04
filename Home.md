# anti-ddos Introduction

anti-ddos is a DDoS (Distributed Denial of Service) detection and mitigation appliance. We are very early-stage, plan on primarily using Python and targeting easy installation on most modern unix-based systems. Hopefully soon we'll be able to claim support for:

- an API and CLI for controlling the system
- net flow collection and storage
- a simple packet analysis engine for DDoS-detection
- and email alarms

## TOC

- [[Home]] - this page
- General Project Pages
  - [[Overview]]
  - [[Background]]
  - [[DDoS Attack Research]]
  - [[Long Term Plan]]
  - [[TODOs]]
- User Pages
  - [[Configuration]] - a simple YAML file based that initiates modules
- Internals
  - [[Module Subsystem]] - understand how modules fit in the container and communicate
  - [[Event Subsystem]]
    - [[Event Engines]] - input, output and analysis components
  - [[Interface Components]] - ways to interact with the user, like WebUIs and CLIs
  - [[Utility Components]] - internal systems: databases, logging, snapshotting
  - [[Common Data Types]] - used throughout the interface and code

## Terminology

- Module: a loadable, configurable component in this modular architecture
- Event: a thing at a specific time (and duration)
- Engine: a event-processing module

## Contact

- **Home**: https://github.com/radicallyopensecurity/anti-ddos
- **Email**: devin@radicallyopensecurity.com
- **IRC**: (ask for information)