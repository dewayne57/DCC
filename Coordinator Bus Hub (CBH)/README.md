# Coordinator Bus Hub (CBH)

The Coordinator Bus Hub is an active multiport hub for star and tree installations of the Coordinator Bus.

## Intended functions

- Connect independent bus branches and contain branch faults where feasible.
- Regenerate clock and SYNC timing with bounded latency and skew.
- Monitor branches and support controlled recovery after faults.

## Architecture

The CBH extends the timing and control network between Intelligent Power Stations; it does not replace the Layout Controller or act as a power station. The design must support a coordinator elected on any eligible branch and maintain partition safety. Timing and cross-branch election details remain open.

## Project layout

- `hardware/` - Reserved for hub hardware designs and documentation.
- `firmware/` - Reserved for hub firmware.

This project is a placeholder; see [Architecture](../ARCHITECTURE.md) for the active hub requirements.
