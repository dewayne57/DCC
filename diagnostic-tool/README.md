# DCC Diagnostic Tool

Starter project for a PIC18F47Q43-based diagnostic tool intended to decode DCC packets and print rail traffic over a serial console.

## Intended functions

- Monitor DCC signaling on the rails.
- Decode packets and display observed traffic for troubleshooting.

## Architecture

The diagnostic tool is a development and troubleshooting aid, not a required control, timing or power-plane component. It observes rail traffic rather than providing authoritative layout state.

## Layout

- `hardware/` - KiCad starter project files and hardware notes.
- `firmware/` - PIC18F47Q43 firmware starter files intended for Visual Studio Code.

See [Architecture](../ARCHITECTURE.md) for the overall system.
