# Command Station Cab (CAB)

Starter project for a PIC18F47Q43-based handheld or panel-mounted operator cab.

## Intended functions

- Allow operators to request locomotive speed, direction and function changes.
- Provide access to other layout controls and synchronize state when connected.

## Architecture

The cab is an operator interface to the Layout Controller, which owns authoritative device state. Wired cabs are the primary interface, with RS-485 as the preferred bus candidate; wireless cabs may connect through an optional gateway. The cab does not itself serve as the system's command station.

## Layout

- `hardware/` - KiCad starter project files and hardware notes.
- `firmware/` - PIC18F47Q43 firmware starter files intended for Visual Studio Code.

See [Architecture](../ARCHITECTURE.md) for system requirements and open design decisions.
