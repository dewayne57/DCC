# Regional Gateway (RG)

The Regional Gateway connects network segments in larger or geographically distributed layouts.

## Intended functions

- Route application messages between independently protected network segments.
- Help isolate communication faults at regional boundaries.

## Architecture

The RG connects control-plane regions to the broader system while preserving independent network segments. It is not simply an electrical repeater, and timing distribution across gateways needs a separate deterministic design. Regional boundaries do not necessarily coincide with track power or synchronization boundaries.

## Project layout

- `hardware/` - Reserved for gateway hardware designs and documentation.
- `firmware/` - Reserved for gateway firmware.

This project is a placeholder; its hardware, firmware and interfaces remain to be designed. See [Architecture](../ARCHITECTURE.md).
