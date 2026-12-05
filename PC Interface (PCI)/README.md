# PC Interface (PCI)

The PC Interface connects a computer to OpenRailFabric for operation and administration.

## Intended functions

- Provide a connection for operator software and configuration tools.
- Support discovery and diagnostics through the system's control interfaces.

## Architecture

The PCI provides computer access to the control plane alongside cabs and other operator interfaces. The Layout Controller remains authoritative for desired device state. USB and a network API are candidate interfaces; their details remain to be specified.

## Project layout

- `hardware/` - Reserved for interface hardware designs and documentation.
- `firmware/` - Reserved for interface firmware.

This project is a placeholder; its hardware, firmware and interfaces remain to be designed. See [Architecture](../ARCHITECTURE.md).
