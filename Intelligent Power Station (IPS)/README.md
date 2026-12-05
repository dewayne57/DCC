# Intelligent Power Station (IPS)

Starter project for a PIC18F47Q43-based DCC rail power station.

## Intended functions

- Construct DCC packets locally and drive a protected track power district.
- Monitor current, voltage and temperature and respond to faults.
- In AUTO mode, elect or follow a coordinator and synchronize with other power stations.
- In LEGACY mode, accept conventional DCC input and operate as a protected booster.

## Architecture

The IPS implements local timing, signaling and power output while the Layout Controller owns authoritative desired state. The coordinator is an elected role within an IPS, not a separate required device. Power station hardware and firmware are starter projects; the functions above are architectural goals, not a claim of completed implementation.

## Layout

- `hardware/` - KiCad starter project files and hardware notes.
- `firmware/` - PIC18F47Q43 firmware starter files intended for Visual Studio Code.

See [Architecture](../ARCHITECTURE.md) for system requirements and open design decisions.
