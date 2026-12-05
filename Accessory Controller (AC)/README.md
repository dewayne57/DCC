# Accessory Controller (AC)

The Accessory Controller operates layout devices such as turnouts, signals and lighting.

## Intended functions

- Receive device commands and drive the appropriate accessory outputs.
- Report relevant device status and faults through the layout control network.

## Architecture

The AC is a control-plane node, separate from the Intelligent Power Stations that supply track power. It acts on requests managed by the Layout Controller and may connect through a regional network. CAN, LCC/OpenLCB and documented adapters are candidates for the accessory network.

## Project layout

- `hardware/` - Reserved for hardware designs and documentation.
- `firmware/` - Reserved for controller firmware.

This project is a placeholder; its hardware, firmware and interfaces remain to be designed. See [Architecture](../ARCHITECTURE.md).
