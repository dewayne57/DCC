# Wireless Gateway (WG)

The Wireless Gateway is an optional bridge for wireless cabs.

## Intended functions

- Connect wireless operator devices to the layout control system.
- Relay cab requests and relevant system state between wireless devices and the wired network.

## Architecture

The WG provides optional operator access to the control plane; the Layout Controller retains authority over device state. Normal wired operation does not require the gateway. BLE and Wi-Fi are candidates for the wireless interface.

## Project layout

- `hardware/` - Reserved for gateway hardware designs and documentation.
- `firmware/` - Reserved for gateway firmware.

This project is a placeholder; its hardware, firmware and interfaces remain to be designed. See [Architecture](../ARCHITECTURE.md).
