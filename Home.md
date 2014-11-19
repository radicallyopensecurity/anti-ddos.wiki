# anti-ddos Home

This page is an overview of the documentation.

## [[Requirements and Goals]]

anti-ddos is a DDoS (Distributed Denial of Service) detection and mitigation appliance. This document has more details and background.

## [[High Level Architecture]]

It uses a modular architecture where the different modules can communicate via a messaging bus and well-defined interfaces. This allows easy testing, scaling and extensibility. The global configuration system connects this modules.

## [[Component Overview]]

A list of components:

- data collectors
- analyses engines
- alarm interfaces (email)
- reporting interfaces (web, CLI, PDFs) 
- mitigation engines

## [[Data Types and APIs]]

The common data types and interfaces for communicating between modules.

## [[Future Ideas]]

Things like OpenFlow integration.

## Contact

- **Home**: https://github.com/radicallyopensecurity/anti-ddos
- **Email**: devin@radicallyopensecurity.com
- **IRC**: (ask for information)