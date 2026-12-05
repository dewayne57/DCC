# Feedback Controller (FC)

The Feedback Controller collects and reports observed conditions on the railroad.

## Intended functions

- Monitor occupancy detectors and other layout sensors.
- Report observations and, where supported, RailCom data to the control network.

## Architecture

The FC is a control-plane feedback node. It provides observations to the Layout Controller, which maintains authoritative desired state; a reported observation is distinct from a commanded state. It may connect through a regional network, using an interface such as CAN, LCC/OpenLCB or a documented adapter.

## Project layout

- `hardware/` - Reserved for sensor interface designs and documentation.
- `firmware/` - Reserved for feedback controller firmware.

This project is a placeholder; its hardware, firmware and interfaces remain to be designed. See [Architecture](../ARCHITECTURE.md).
