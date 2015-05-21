## Overall Goals

The goal is to detect a DDoS attack on the network and take the steps necessary for mitigation.

- Detection is not always possible in a fully automatic way; manual analysis and intervention must be possible.
- Detection needs to be swift. DDoS attacks need to be detected before they can actually deny service.
- Different modules need to be supported. Different companies may have different requirements. In addition, will enable the tool to support further scientific research into DDoS attacks.

## Phase 0
The first step will focus around defining the bus. The bus is the core of the system and will carry information gathered from the network to the correlation engines, and from the correlation engines to the reporting engines.
The format of the message must be concise enough to enable fast transmission, as well as contain the information necessary for each engine. The format needs to be adaptable as well, in order to enable different modules.

## Phase 1
After the bus has been defined, work on the basic modules can begin. The goal of these modules is to provide the base functionality.
The first three modules to be implemented are:


1. Netflow Sensors: The Netflow sensor will collect Netflow data from the network
2. Correlation Engine using Boolean logic: The correlation engine will use statistical techniques in order to compare current traffic to a baseline. If the traffic exceeds certain thresholds, an anomaly is detected.
3. API and Command-Line Interface: The Command-Line Interface will be used by the program to provide information and for feedback.

## Phase 2 and beyond
After the base functionality, more different modules can be 
Following is a list of different modules, sorted by task, that would expand the software with additional functionality

The following modules are suggested that provide more options for providing network information:
- Pcap sensor
- logfile sensor
- SNMP sensor

The following modules are suggested that provide different methods of attack detection:
- Correlation engine using Bayesian logic
- Processing Engine Expert
- State Machine

There are two different methods of reacting to DDoS attacks. The first is simply reporting, where network managers or other systems are informed of the DDoS attack. The second is the activation of an automated mitigation engine.
Suggested modules are:
- Reporting Engine SMS
-- A simple method that sends a text message using SMS to network managers when an attack is detected.
- Reporting Engine SNMP trap
-- An engine capable of sending an SNMP trap message.
- Mitigation Engine

In addition, a Graphical User Interface and/or Mobile Interface would increase the usability of the system.
- GUI
- Mobile Interface.