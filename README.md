# Overview
## Intro
- This is a dual redundant, fault resistant flight computer built on the RP2350. The flight computer is built from two identical flight controllers which communicate over an SPI bridge with a secure protocol to avoid miscommunication. Both controllers can take control of the rocket if one fails and both can drive I/O. One controller can shut down another if necessary by deactivating it's power domain, but both controllers can never be off.
- The controller's fault detection is built on a model and dynamic decision making on the MCU (potentially consider an algorithm that determines failure modes and adapts)
- As many flight controllers as wanted can be stacked to make the flight computer redundant to the N°th degree.


Personal dev notes : keep it cost effective, compact and robust + modular.
Consider a pressure vessel design for the board or a black box style design to stand out more (honeycomb structure to absorb impact / whipple shield structure)

>[!Note]
>For more detailed information as to the system architecture, consult the [[AETHER Flight Computer System Documentation]]
>For a thorough understanding and overview of the PCB's themselves, consult the [[AETHER Flight Controller PCB application notes & calculations]]