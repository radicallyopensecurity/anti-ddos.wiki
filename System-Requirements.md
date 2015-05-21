## Phase 1 Requirements
The following requirements must be met in order to deliver a working product.

#### Input Requirements:
- The system must be able to accept netflow input.

#### Detection Requirements:
- The system must be able to detect anomalous network behaviour.
- The system must be able to analyse network traffic in order to determine with reasonable certainty whether or not a DDoS attack is in progress.

#### Output Requirements:
- The system must be able to output statistics and trend analyses.
- The system must be able to give top-10 lists of the following:
  - Protocols used.
  - Services used, with or without filtering by protocol.
  - Most used IP address.

#### Control Requirements:
- The system must offer a Command-Line Innterface.
- The system must offer an API for use in existing software or independent developments.
- The system must support configuration in a textfile editable with an external editor.
- The system configuration must be in one place, as well as portable.

#### Environment Requirements:
- Hardware requirements must be defined.
- The system must be able to run on dedicated hardware and on a virtual machine.

#### Project Management Requirements:
- A development environment must be set up.
- The software must be open source.
- Existing software can be re-used where possible.
- The license will be based on re-used software.
- The code should be object-oriented.
- The system should contain an API interface from the start.
- The code must be secure.
- Different areas of use must be kept in mind.
- The software should run on Unix based systems.
- The system must support both IP6 and IP4 from the start.

## Phase 2 Requirements
The following requirements are necessary in order to provide a system that has more benefits than existing systems.
After Phase 1 is completed, items need to be re-prioritized.

#### Input Requirements:
- The system must accept the following network traffic input:
  - SNMP statistics.
  - Wiretap.
    - Stored in pcap format.
    - Inline PCAP.
  - Logfiles.
- In addition, the system should be able to accept flow information from multiple sources.

#### Detection Requirements:
- The system should be capable of detecting anomalies as fast as possible, either automatically or manually.
- The system should relate IP adresses to Autonomous System Numbers of defined zones.
- The system should provide templates for thresholds and types of detection rules.
- The system should provide a pre-populated adjustable ruleset, based on experience.
- The system should incorporate ICMP information, such as ICMP unreachable.
- The system should keep a baseline of normal traffic.
  - The rate of baseline traffic change should be configurable.
- The system should 

## Optional Requirements
The following requirements provide more functionality to an already existing and usable system.

#### Input Requirements:
- The following flow-based network traffic inputs could be accepted:
  - Juniper: cflow / jflow
  - Others: NetStream / IPFIX / Openflow / Sflow

#### Detection Requirements:
- The system could provide a connection to a reputation and fingerprint database on a central repository.
- The pre-populated adjustable ruleset could be updated through software upgrades.
- The traffic baseline could take the time of day, the day of the week, etc. into account
