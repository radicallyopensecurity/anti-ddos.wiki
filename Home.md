# anti-ddos Home

This page is an overview of the documentation.

## Terminology

- Module: a loadable, configurable component in this modular architecture
- Event: a thing at a specific time (and duration)
- Engine: a event-processing module

## [[Requirements and Goals]]

anti-ddos is a DDoS (Distributed Denial of Service) detection and mitigation appliance. This document has more details and background.

## [[High Level Architecture]]

It uses a modular architecture where the different modules can communicate via a messaging bus and well-defined interfaces. This allows easy testing, scaling and extensibility. The global configuration system connects this modules.

## Event Subsystem

A large portion of the logic is dedicated to event processing. For an overview go to [[Event Subsystem]] or see the overview of [[Event Engines]], including:

- data collectors
- analyses engines
- alarm interfaces (email)
- mitigation engines

## Components

- [[Interface Components]] - ways to get to a running system for a user. Web UIs, CLIs, etc...
- [[Utility Components]] - notes about internal systems, like low-level storage.
- and some common [[Data Types and APIs]] that are used throughout

## [[Future Ideas]]

Small notes about possible future improvements.

## Contact

- **Home**: https://github.com/radicallyopensecurity/anti-ddos
- **Email**: devin@radicallyopensecurity.com
- **IRC**: (ask for information)