# OpenRailFabric — Distributed Model Railroad Control System

A scalable, open-source, open-hardware model railroad control system built on NMRA DCC standards. This project enables distributed control, timing, and power generation across layouts of any size while maintaining a coherent authoritative view of the railroad.

## System Overview

The OpenRailFabric system is organized around three architectural planes:

1. **Control Plane** – Desired device state, commands, configuration, discovery and feedback (managed by Layout Controller)
2. **Timing Plane** – Deterministic clock, packet scheduling and synchronization (distributed from elected Coordinator)
3. **Power Plane** – Local generation and amplification of track/accessory signaling, protection and measurement (Intelligent Power Stations)

The layout controller owns authoritative desired state. Power stations maintain verified local copies and construct DCC packets locally. Multiple power stations can operate in an AUTO mode with automatic coordinator election and failover, or in LEGACY mode as conventional DCC boosters.

## Component Architecture

| Component | Description | Location |
|-----------|-------------|----------|
| **Layout Controller (LC)** | Authoritative device state, cab requests, ownership, routing, configuration, authorization and diagnostics. The command station. | `Layout Controller (LC)/` |
| **Intelligent Power Station (IPS)** | Local DCC construction, timing engine, H-bridge, current/voltage/temperature monitoring and protection. Can operate in AUTO mode (with coordinator election) or LEGACY mode (conventional booster). | `Intelligent Power Station (IPS)/` |
| **Coordinator Bus Hub (CBH)** | Active multiport distribution, timing regeneration and branch fault containment for star/tree topologies. | `Coordinator Bus Hub (CBH)/` |
| **Command Station Cab (CAB)** | Handheld or panel-mounted operator interface for controlling locomotives, functions and other layout controls. | `Command Station (CAB)/` |
| **Accessory Controller (AC)** | Operates turnouts, signals, lighting or other layout devices. | `Accessory Controller (AC)/` |
| **Feedback Controller (FC)** | Reports occupancy, sensors, RailCom data and other observed conditions. | `Feedback Controller (FC)/` |
| **Regional Gateway (RG)** | Routes application messages between independently protected network segments for large layouts. | `Regional Gateway (RG)/` |
| **Wireless Gateway (WG)** | Optional bridge for wireless cabs; not required for normal wired operation. | `Wireless Gateway (WG)/` |
| **PC Interface (PCI)** | Computer interface for operation, configuration, discovery and diagnostics. | `PC Interface (PCI)/` |

## Development Projects

Additional reference implementations and examples:

- `diagnostic-tool/` – Packet monitor for decoding and displaying DCC traffic seen on the rails
- `signal-controller-example/` – Example layout accessory controller for signals or building effects

## Design Goals

- Plug-and-play operation for ordinary model railroad operators
- Open, documented hardware, firmware, software and communications interfaces
- Compatibility with NMRA DCC standards and practical interoperability with existing equipment
- Automatic coordinator election and failover with identical, interchangeable power stations
- Distributed real-time processing; central controller need not generate track waveforms
- Scalable addressing, segmented networks and independent fault containment
- Hot-pluggable cabs and network peripherals
- Robustness against wiring mistakes, disconnections, packet loss, resets and power interruptions
- Fail-safe, self-healing and self-diagnosing operation
- Modular, maintainable implementations with replaceable components

## Communications Architecture

The system uses multiple communications interfaces:

| Interface | Preferred Technology |
|-----------|----------------------|
| Wired cab bus | RS-485 |
| Power station control network | CAN / CAN FD (Coordinator Bus) |
| Timing network | Differential CLK and SYNC channels |
| Large-layout backbone | Ethernet or fiber with regional gateways |
| PC interface | USB and/or network API |
| Accessory/feedback network | CAN, LCC/OpenLCB or adapters |
| Wireless cabs | Optional BLE/Wi-Fi gateway |
| Legacy booster input | Conventional DCC interface |

## Common Project Structure

Each component project keeps hardware and firmware together:

- `hardware/` – KiCad project files, schematics, PCB layouts and hardware documentation
- `firmware/` – PIC18F47Q43-oriented C firmware for editing in Visual Studio Code
- `README.md` – Component-specific documentation

All projects target the **PIC18F47Q43 microcontroller family**.

## Interoperability with Existing DCC Systems

The OpenRailFabric system is designed to work alongside existing DCC command stations and boosters:

### Legacy Mode

Each Intelligent Power Station can operate in **LEGACY mode**, accepting conventional external DCC signaling and functioning as a protected booster without participating in intelligent coordinator election. This allows:

- Using an existing DCC command station (from Digitrax, NCE, MRC, etc.) to control one or more IPS boosters
- Gradual migration from legacy DCC to OpenRailFabric by running both systems together
- Protection and monitoring features of OpenRailFabric boosters even with legacy command stations
- No special configuration needed—simply set the IPS to LEGACY mode and connect conventional DCC input

The IPS provides current/voltage/temperature monitoring and fault protection regardless of mode, making legacy systems more robust.

## Simplest Layout Configuration

The minimum viable OpenRailFabric layout requires three components:

```
Operator
   │
   └─ Cab (CAB)
        │
        └─ RS-485
           │
        Layout Controller (LC)
           │
           └─ CAN/SYNC
              │
         Intelligent Power Station (IPS)
              │
              └─ Track Output
```

**Components:**
- 1× **Cab (CAB)** – Handheld throttle for operator control
- 1× **Layout Controller (LC)** – Authoritative system controller
- 1× **Intelligent Power Station (IPS)** – Generates DCC waveforms and powers track

**How it works:**
1. Operator uses the cab to send throttle commands and function requests
2. Cab communicates with LC via RS-485 wired connection
3. LC manages train roster, function states, and routes commands to the IPS
4. IPS generates DCC packets locally and drives track output
5. System automatically handles all timing, coordination and protection

**Features at this scale:**
- Single track district with fault protection
- Real-time feedback on current/voltage/temperature
- Safe operation with proper deceleration on faults
- Foundation for future expansion

This is a complete, operational model railroad with modern DCC control.

## Expansion: Growing Your Layout

The OpenRailFabric architecture scales from a simple 1-cab layout to club-size installations by adding components systematically.

### Adding Power Districts

When a single IPS cannot supply sufficient power for the entire track network:

```
Layout Controller (LC)
   │
   ├─ CAN
   │  ├─ IPS 1 ──→ Track District 1
   │  ├─ IPS 2 ──→ Track District 2
   │  └─ IPS 3 ──→ Track District 3
   │
   └─ [Coordinator Bus]
      ├─ [CBT] ─ IPS 1 ─ IPS 2 ─ IPS 3 ─ [CBT]
                 Clock and SYNC distribution
```

**Adding IPS units:**
- Connect additional IPS units to the **Coordinator Bus** in a daisy chain
- One IPS automatically elects as **Coordinator Master** (distributes clock and SYNC timing)
- Other IPS units operate as **Coordinator Followers** (synchronized to the master)
- If the master fails, a follower automatically takes over (failover)
- The LC maintains command authority over all districts

**Benefits:**
- Each district is independently protected and monitored
- Single point of failure (one IPS) affects only that district, not the whole layout
- More scalable current delivery for larger layouts
- Easier troubleshooting with isolated power sections

### Regional Expansion: Multiple Synchronization Domains

For very large layouts, divide the railroad into **regions**:

```
                    Layout Controller (LC)
                           │
                    ┌──────┴──────┐
                    │             │
              CAN Gate 1    CAN Gate 2
                    │             │
        [Coordinator  ]  [Coordinator Bus Segment B]
        Bus Segment A]
         │            │             │
      [CBT]        [CBH]         [CBT]
       │            │ ├─ IPS 4 ─┐  │
       IPS1─IPS2─IPS3─┤ ├─ IPS 5 ├──┤
        │             │ └─ IPS 6 ─┘  │
      [CBT]        [CBT]           [CBT]
     Region A                     Region B
     (Downtown)              (Staging Yards)
```

**Regional gateways route** messages between independent segments while maintaining electrical isolation. This allows:

- Independent track power systems in separate geographic areas
- Different operating schedules or train rosters per region
- Isolation of electrical faults to a single region
- Future wireless gateway bridges to connect remote locations

### Growing Cabs and Control

As the layout grows, additional features can be added:

- **Multiple wired cabs** – Hot-plug additional CAB units on the RS-485 cab bus; the LC automatically syncs state across all cabs
- **Wireless gateway** – Add a Wireless Gateway (WG) to support wireless cabs while keeping core wired infrastructure
- **Accessory controllers** – Connect AC units to control turnouts, signals, and lighting via CAN
- **Feedback nodes** – Add Feedback Controllers (FC) to monitor occupancy, RailCom data and sensor inputs

### From Starter to Club Layout

**Small home layout (1 person):**
- 1 Cab + 1 LC + 1 IPS
- Simple daisy-chain track
- Total power: ~5A continuous

**Medium layout (4 person club):**
- 2–4 Cabs + 1 LC + 2–3 IPS units on Coordinator Bus
- Divided into 2–3 power districts
- Accessory and feedback controllers for signals and occupancy
- Total power: 10–20A continuous

**Large club layout (10+ person operation):**
- 6–10 Wired or wireless cabs + 1 or more LCs
- 4–8 IPS units organized into 2+ regional groups
- Dedicated CBH for star topology in high-traffic areas
- Complete accessory control and RailCom feedback
- Total power: 20–50A+ continuous

Each step maintains full backward compatibility and requires minimal reconfiguration.

## Getting Started

Open `DCC.code-workspace` in Visual Studio Code to work with all projects together. Each component directory contains its own README.md with specific setup and development instructions.

## Documentation

- `ARCHITECTURE.md` – Detailed system architecture, design decisions, electrical boundaries, timing requirements and protocols
- Component READMEs – Individual project documentation in each component directory
