This is the documentation for the AETHER Flight Computer system, which consists of two AETHER Flight Controllers, external arming switches and other hardware. 
This document covers hardware features, external communication with other modules, and inter - controller communication, as well as the main logic behind the code being run on each flight controller.

>[!Note]
>For a detailed overview on the actual design of the PCB and it's internal architecture, see [[AETHER Flight Controller PCB application notes & calculations]]
>For a quick presentation of the system, see 
# Unit Assembly
## Mechanical mounting
- The boards are mounted on a 3D printed frame that provides the mounting interfaces for the arming switches and batteries using 6mm standoffs and standard M3 hardware.
- The optional impact shields are mounted to the top of the flight computer assembly and to the bottom.
- Arming switches and their locks are fit to the assembly, and integrated into the rocket's flight module.
## Electrical
- The inter board communication link must be connected and secured
- Connections to external temperature sensors and other devices on board the rocket should be connected over the multi board cable harness

## Rocket integration


# Software

>[!Note]
>This is an architectural overview of the system. To see the precise applications of theese algorithims, consult the _source code_
### Inter board protocol and decision tree
- **Authority (board - in - command) system**
```mermaid
flowchart LR
  GP([GPIO]) --> IOman
  AUTHORITY --> IOman
	IOman{"Hardware IO Managment - SN74 Logic gate buffer"}
	pad --> resin(10K Sense resistor) --> GP
	IOman -->|HIGH| reso(Output resistor) --> pad(Output pad)
```

### Base telemetry collection and transfer

### Radio telemetry 