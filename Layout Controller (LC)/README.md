# Layout Controller (LC)

The Layout Controller is the system's command station and authoritative source of desired device state.

## Intended functions

- Process cab requests and manage locomotive and device state, ownership and routing.
- Coordinate configuration, discovery, authorization and diagnostics.
- Exchange commands and feedback with power stations and other control-plane nodes.

## Architecture

The LC manages the control plane; it does not need to generate track waveforms. Intelligent Power Stations maintain verified local state and construct DCC packets locally. Cabs, PC interfaces and optional gateways provide operator access, while regional gateways can connect larger networks.

## Project layout

- `hardware/` - Reserved for controller hardware designs and documentation.
- `firmware/` - Reserved for controller firmware.

This project is a placeholder; its hardware, firmware and interfaces remain to be designed. See [Architecture](../ARCHITECTURE.md).
