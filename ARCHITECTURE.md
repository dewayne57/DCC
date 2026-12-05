# OpenRailFabric — Distributed Model Railroad Control System
## System Architecture and Engineering Guidelines

**Revision:** 0.5 — OpenRailFabric project namespace  
**Status:** Draft, subject to engineering validation  
**Date:** 2026-12-05

## 1. Purpose and scope

Develop an open-source, open-hardware model railroad control system that scales from a single locomotive and power station to a large club or exhibition layout. DCC is an external signaling protocol, not the internal representation of layout state. The system distributes control, timing and power generation while maintaining a coherent authoritative view of the railroad.

In this document, **shall** denotes a baseline requirement, **should** denotes a preferred design guideline, and **candidate** denotes an implementation proposal requiring evaluation. Numerical examples are not validated specifications.

## 2. Design goals

- Plug-and-play operation for ordinary model railroad operators; advanced configuration is optional.
- Open, documented hardware, firmware, software and communications interfaces.
- Compatibility with applicable NMRA DCC standards and practical interoperability with existing equipment.
- Identical, interchangeable intelligent power stations with automatic coordinator election and failover.
- Distributed real-time processing; the central controller need not generate track waveforms.
- Scalable addressing, segmented networks and independent fault containment; no arbitrary small application-level layout limit.
- Hot-pluggable cabs and network peripherals within specified electrical limits.
- Robustness against wiring mistakes, disconnections, packet loss, resets and power interruptions.
- Fail-safe, self-healing and self-diagnosing operation; uncertain state must not produce uncontrolled outputs.
- Modular, maintainable implementations with replaceable components and reproducible builds.
- Low cost and readily available components where consistent with reliability.

## 3. Architectural separation

| Plane | Responsibility |
|---|---|
| Control | Desired device state, commands, configuration, discovery and feedback |
| Timing | Deterministic clock, packet scheduling and synchronization |
| Power | Local generation and amplification of track or accessory signaling, protection and measurement |

The layout controller owns authoritative desired state. Power stations maintain verified local copies and construct DCC packets locally. Observed state and desired state shall be distinguished; a command acknowledgment is not proof that a locomotive or turnout physically executed a command.

```mermaid
flowchart TD
    CAB[Wired cabs] --> LC[Layout controller]
    PC[PC / 
        operator interface] <--> LC
    WG[Optional 
        wireless gateway] <--> LC
    LC <--> BB[Control backbone]
    BB <--> G1[Regional gateway /
         group network]
    BB <--> G2[Other regions]
    G1 <--> PS1[Power station - 
        elected coordinator]
    G1 <--> PS2[Power station - 
        follower]
    G1 <--> AC[Accessory and 
        feedback nodes]
    PS1 -->|Clock and SYNC| PS2
    PS1 --> D1[Power district 1]
    PS2 --> D2[Power district 2]
```

## 4. Component terminology and roles

| Component | Role |
|---|---|
| Layout Controller (LC), also Command Station | Authoritative device state, cab requests, ownership, routing, configuration, authorization and diagnostics |
| Cab | Handheld operator interface for locomotives, functions and other layout controls |
| Intelligent Power Station (IPS), also Booster | Local DCC construction, timing engine, H-bridge, current/voltage/temperature monitoring and protection |
| Coordinator Master (CM), also Coordinator | Temporary elected role within an IPS; schedules packets and distributes timing for its group |
| Coordinator Follower (CF) | IPS synchronized to the elected coordinator; capable of becoming coordinator in AUTO mode |
| DCC Signaling Engine | Deterministic packet-to-waveform generator within an IPS |
| Regional Gateway | Routes application messages between independently protected network segments |
| Coordinator Bus (CB) | Shared control and deterministic timing network connecting IPS units |
| Coordinator Bus Segment (CBS) | Electrically continuous, terminated multidrop portion of the CB |
| Coordinator Bus Hub (CBH) | Active multiport distribution, timing regeneration and branch fault containment |
| Coordinator Bus Terminator (CBT) | Removable termination plug for a segment endpoint |
| Network Hub | Provides fault-contained network branches and, where applicable, protected cab power |
| Accessory Controller | Operates turnouts, signals, lighting or other layout devices |
| Feedback Node | Reports occupancy, sensors, RailCom data where supported, and other observed conditions |
| Wireless Gateway | Optional bridge for wireless cabs; not required for normal wired operation |
| Operator Application | PC or other interface for operation, configuration, discovery and diagnostics |

These names are working terminology, not final product names. A coordinator is a role, not a separate required product.

## 5. Layout hierarchy and electrical boundaries

- **System:** Entire managed railroad and its global device namespace.
- **Region:** Communications segmentation and routing boundary.
- **Synchronization domain:** All track outputs that can be electrically bridged and therefore require compatible instantaneous waveforms and polarity.
- **Power station group:** Local timing distribution, coordinator election and redundancy boundary.
- **Power district:** Individually protected track output.

A group belongs to a synchronization domain. Multiple groups may share a domain only if their packet schedule, clock phase, polarity and special timing events remain coordinated. Independent groups may use different schedules only where electrical isolation prevents conflicting outputs from being bridged. Insulated rail gaps alone do not guarantee isolation because rolling stock pickups can bridge them.

The default installation shall use one group and one synchronization domain. Regional boundaries need not coincide with electrical boundaries. Cross-domain transitions, reverse loops, programming tracks and RailCom cutouts require explicit engineering rules. Do not enable independent unsynchronized outputs on bridgeable districts.

## 6. Operating modes

Each IPS shall have two user-selectable modes:

| Mode | Behavior |
|---|---|
| AUTO | Discover network, elect or follow a coordinator, synchronize and generate DCC locally |
| LEGACY | Accept conventional external DCC signaling and operate as a protected booster; do not participate in intelligent timing election |

There shall be no manual master/slave assignment or required operator priority configuration. A functioning coordinator should not be displaced merely because another station joins. On a full startup, election is automatic. A late-joining or restarted station follows the existing valid coordinator.

Physical mode selection is preferred. Removable coordinator bus termination plugs are preferred over onboard termination switches. Group assignment and advanced settings should be stored in nonvolatile memory and configured through the layout controller. Mode changes shall disable outputs before reconfiguration. Mixed legacy/intelligent districts must not be bridged unless their waveform compatibility is established.

## 7. Coordinator election and failover

All AUTO power stations use identical hardware and firmware. Each has a permanent 128-bit device UUID and can generate or receive timing.

### 7.1 Startup

1. Disable track output and timing transmitters; initialize communications receivers.
2. Listen for valid coordinator announcements for the configured group.
3. If a valid coordinator exists, join as follower and acquire state.
4. If no valid announcement arrives before timeout, enter candidate state, not immediately timing-master state.
5. Arbitrate ownership on the control network using permanent device UUIDs; resolve simultaneous claims before enabling timing transmitters.
6. Establish exclusive timing ownership, announce the new coordinator session, and initialize timing and packet scheduling.
7. Enable track output only after state, timing, polarity and authorization checks pass.

### 7.2 Announcements and arbitration

Periodic coordinator announcements identify the group, current master ID, session/generation, sequence and status. A different master ID or inconsistent session triggers conflict handling. A session identifier must distinguish resets and successive coordinator terms; stale messages must not restore old authority.

CAN/CAN FD is the preferred candidate for group communications because it supports nondestructive arbitration. Election identifiers must be unique within the arbitration domain; truncating UUIDs into CAN identifiers is insufficient. Among equally eligible candidates in a confirmed election, the lexicographically lowest full UUID (unsigned network-order bytes) wins. An existing valid coordinator is not preempted by a lower UUID. Hardware arbitration resolves simultaneous frames, not ownership by itself: the election protocol must define a claim window, winner confirmation, cancellation of losing claims and conflict handling. A single-node CAN installation must be supported despite lack of a second node to acknowledge frames.

### 7.3 Failover

On master loss, disable affected track outputs as required, release timing ownership, elect a replacement, verify state and resume at a valid boundary. Standbys should retain sufficient state and pending packet information for rapid recovery. Initial implementation may interrupt track power briefly; seamless failover is not required.

A returning former master joins as follower. If two coordinators are detected, inhibit affected track outputs and resolve ownership before restarting. Timing-driver enable shall default to disabled and be supervised by hardware watchdogs.

### 7.4 Network partition safety

Silence does not prove the absence of a master. CAN arbitration cannot resolve claims across disconnected segments. Separate timing ownership from permission to energize track. A disconnected group must not independently energize track that may be bridged to another active domain segment.

Candidate mechanisms include controller-issued renewable authorization leases, topology-aware interlocks and quorum-based ownership. The final mechanism must prevent overlapping valid track authorizations across partitions, including reconnection and controller restart. An isolated single-station installation must remain practical. This is an unresolved critical design issue.

## 8. Timing and DCC packet generation

- A group coordinator distributes a common differential clock and a hardware start-of-packet synchronization pulse (SYNC).
- All synchronized stations generate identical packet contents, bit timing, polarity and applicable cutouts.
- A candidate master clock is 1 MHz (1 us resolution); 500 kHz is another candidate. Nominal DCC half-bit examples are 58 us for one and 100 us for zero; verify against applicable NMRA requirements.
- Use hardware timers, output compare, DMA or programmable logic rather than interrupt latency to determine track edges.
- The master should receive its own distributed timing through the same receiver path as followers.
- Double-buffer upcoming packets and commit only verified packets at a defined boundary.
- A SYNC pulse alone cannot guarantee identical waveforms; packet identity and phase must also be verified.
- Prefer variable packet periods to preserve track bandwidth. Fixed slots are an alternative only if valid DCC bit boundaries and preamble rules are maintained.
- Account for propagation delay, receiver skew, clock/SYNC sampling, H-bridge delay, output voltage mismatch and current when adjacent districts are bridged.

### Logical timing messages

| Message | Function |
|---|---|
| COORDINATOR_ANNOUNCE | Master identity, session, heartbeat and group status |
| MASTER_CLAIM | Candidate election and ownership negotiation |
| PACKET_PREPARE | Upcoming packet identity, sequence, state revision and expected packet digest |
| Physical SYNC | Deterministic commit/start boundary for prepared packet |

The coordinator may distribute compact descriptors rather than waveform edges. Stations independently construct the packet from verified state. A station with missing or inconsistent preparation shall inhibit its output before divergence. A digest is an error-detection aid, not an absolute proof of equality; define coverage including timing metadata and cutouts. The exact packet scheduler, preamble handling, sequence rules and recovery behavior remain to be specified.

## 9. Communications architecture

| Interface | Preferred candidate |
|---|---|
| Wired cab bus | RS-485; investigate XpressNet compatibility |
| Power station control network | CAN / CAN FD |
| Timing network | Separate differential CLK and SYNC channels with tri-state drivers |
| Large-layout backbone | Ethernet or fiber, with regional gateways |
| PC interface | USB and/or network API |
| Accessory and feedback network | CAN, LCC/OpenLCB or documented adapters |
| Wireless cabs | Optional BLE/Wi-Fi gateway |
| Legacy booster input | Applicable conventional DCC interface |

Do not assume a single physical bus can span an unlimited layout. Specify maximum length, node count, stub length, termination, loading, bitrate and forwarding latency per segment. Regional gateways should forward application messages between independent arbitration domains rather than merely repeat electrical signals. Timing distribution across gateways requires separate deterministic design.

### Cab interface

Wired cabs are the primary operator interface. Support multiple hot-pluggable cabs, automatic identification, state synchronization on reconnect and configurable control-loss behavior. A cab should not be the sole owner of locomotive state. Endless rotary encoders are preferred where practical to avoid stale absolute throttle positions. A nominal 12 V cab supply with local regulation is a candidate to reduce cable voltage-drop sensitivity. Protect each powered port independently where fault containment is required.

RJ12/6P6C is a candidate for XpressNet interoperability; confirm official electrical and pinout requirements before implementation. Do not assume physically identical modular connectors are electrically interchangeable. Wireless operation should remain optional.

### 9.1 Coordinator bus physical interface

The CB shall use two identical 8P8C (RJ45-style) connectors per standard IPS and ordinary straight-through CAT5e/CAT6 patch cables. The following pair assignment is a candidate:

| Pins | Proposed function |
|---|---|
| 1, 2 | CAN H, CAN L |
| 3, 6 | CLK differential pair |
| 4, 5 | SYNC differential pair |
| 7, 8 | Isolated bus reference (candidate) |

This is not an approved pinout and is not Ethernet, PoE or LCC compatible. Evaluate keyed alternatives, accidental cross-connection protection, isolation, termination and fault limits before adoption. Power stations have local power supplies; timing cable power is not required. Shared timing lines require tri-state differential transmitters and exclusive ownership.

### 9.2 Linear multidrop topology (baseline)

- Both IPS connectors shall be electrically interchangeable and labeled COORDINATOR BUS 1 and 2, not IN and OUT.
- The two connectors shall be passively wired in parallel with short local transceiver stubs. Bus continuity shall not depend on IPS power, firmware or coordinator role.
- Connect stations in an open-ended daisy chain; do not connect the two ends together to form a passive closed ring.
- Terminate both physical ends of each segment, not intermediate stations. A single IPS is a valid installation, with termination appropriate to the final physical-layer design.
- Prefer removable CBT plugs containing the termination networks for the three differential pairs. Termination impedance shall be validated against nominal 100-ohm CAT5e/CAT6 cable and the selected CAN and timing transceivers; conventional 120-ohm CAN termination is not automatically appropriate.
- Investigate isolation of a failed local transceiver without breaking passive through-continuity. An external cable short can still disable an entire passive segment.
- Physical position, connector choice and installation order shall not determine logical addressing or coordinator mastership.

```mermaid
flowchart LR
    T1[CBT] --- A[IPS 1]
    A --- B[IPS 2]
    B --- C[IPS 3]
    C --- T2[CBT]
```

### 9.3 Active star and tree topology (expansion)

A separate CBH shall support star/tree installations by connecting independent linear segments. Passive multiway splitters are not the preferred solution because of reflections and shared fault exposure.

- Each hub port should have independent protected transceivers, isolation, appropriate fixed termination and fault/status monitoring.
- A branch may contain one IPS or a daisy chain of IPS units; terminate its remote end and the hub end as required.
- The hub shall contain branch shorts and stuck transmitters where feasible, isolate failed branches and attempt controlled recovery after fault clearance.
- Regenerate clock and SYNC with bounded, characterized latency and skew. Timing distribution must accommodate an elected coordinator on any eligible branch.
- A store-and-forward CAN gateway creates separate arbitration domains. Define a group-wide election and ownership protocol across hub ports; do not assume native CAN arbitration spans the hub.
- Branch isolation, hub reset and reconnection shall preserve partition safety and prevent conflicting track outputs.

```mermaid
flowchart TD
    H[Active CBH] --- A[IPS 1]
    A --- B[IPS 2]
    B --- T1[CBT]
    H --- C[IPS 3]
    C --- T2[CBT]
    H --- D[IPS 4]
    D --- E[IPS 5]
    E --- T3[CBT]
```

### 9.4 Redundant ring (future capability)

A true closed redundant ring is not supported by the baseline passive IPS interface. Future ring support would require independent active ports or external active infrastructure, loop management, duplicate suppression, fault routing and deterministic timing recovery. A single cable break should be survivable in a validated redundant implementation. Do not assume that adding a return cable to a passive chain provides redundancy.

### 9.5 Isolation and accidental connection protection

- Use non-magnetic RJ45 connectors and a shared isolated cable-side power domain for local CAN and timing transceivers as the preferred implementation. Use digital isolation and an isolated DC/DC supply; preserve passive through-wiring.
- Ethernet transformers are not suitable for native CAN arbitration or static RS-485 timing states. Transformer-coupled DC-balanced timing encoding remains an optional research alternative, not the baseline.
- Label ports COORDINATOR BUS — NOT ETHERNET; use distinctive connector colors where practical.
- Survival of accidental connection to Ethernet, standards-based PoE and passive PoE shall be an explicit design requirement within a defined voltage, current and energy envelope. Protection must include terminations and reference conductors, not only transceivers. A passive through-bus can propagate externally applied fault voltages to other nodes.
- Monitor abnormal external voltages and unexpected signaling before enabling transmitters. Electrical checks alone do not establish correct connection; require valid protocol/session and timing checks before track authorization.
- Candidate targets: continuous connector fault voltage +/-60 V DC, isolation withstand 2500 V RMS, contact ESD +/-8 kV and air ESD +/-15 kV. These are unvalidated targets; specify fault combinations, duration, energy, isolation test conditions and acceptance criteria before claiming compliance.
- Evaluate common-mode chokes, TVS protection, protected termination and local disconnect circuitry against signal integrity and fault dissipation. A 48 V differential fault across 120 ohms dissipates 19.2 W; ordinary termination resistors cannot be assumed to survive.

## 10. Identity, discovery and configuration

- All intelligent network-capable devices shall possess a permanent 128-bit UUID conforming to RFC 9562 and automatically assigned or discovered local network addresses.
- Distinguish permanent identity, local network address, group/domain assignment and session identity.
- Advertise device type, hardware/firmware revision, capabilities, limits, group and current role.
- Default all intelligent stations to one group; permit descriptive names and advanced assignments through the controller.
- Detect duplicate identities and incompatible protocol versions; do not silently operate with ambiguous ownership.
- Use versioned messages and capability negotiation to support mixed hardware and firmware generations.
- Candidate logical fields: 16-bit group/node IDs, 32-bit packet sequence and generation, 128-bit permanent UUID. These are not finalized and do not define physical capacity.
- A 29-bit extended CAN identifier and CAN FD payloads are candidates; finalize priority, routing, identity and message allocation together.

### 10.1 Permanent device identity

- The UUID shall remain independent of product type, hardware/firmware revision, operating mode, network address, group and coordinator role.
- Firmware updates, configuration resets and ordinary factory resets shall preserve the UUID. Replacing a processor with a factory-derived identity changes the device UUID; transferring configuration to replacement hardware is a separate explicit operation.
- Factory-derived UUIDs should use UUID version 5 (SHA-1 name-based UUID). Devices without a suitable factory identifier should use a provisioned UUID version 4 generated by a trusted random source, preferably on the programming host, and stored in a protected nonvolatile identity record.
- Identical firmware images should be usable on all units of a given hardware type. No manual ID selection or centralized serial allocation is required for factory-derived identities.
- A UUID is an identifier, not an authentication credential. Detect and quarantine duplicate identities; inhibit conflicting authority or outputs until the conflict is resolved. Do not assume that a hash guarantees uniqueness.

### 10.2 Project namespace and deterministic UUID generation

The project name is OpenRailFabric (ORF), an open-source, open-hardware, distributed and extensible model railroad control platform. The intended domain is `openrailfabric.org`; registration and GitHub organization availability remain unconfirmed.

The Java root package and project naming namespace shall be `org.openrailfabric`. The UUID name namespace shall be derived once using UUIDv5 with the standard DNS namespace UUID (`6ba7b810-9dad-11d1-80b4-00c04fd430c8`) and the exact UTF-8 name `org.openrailfabric`. The resulting project namespace UUID is `1aea32dc-35c0-5014-b39b-ab267f89dbd0`; publish and freeze this constant in the protocol specification; the Java package name and UUID namespace serve different purposes.

For factory-derived identities, use UUIDv5(project namespace UUID, canonical hardware identifier). The canonical name shall consist of an immutable hardware identifier scheme prefix, a colon, and lowercase hexadecimal bytes in the scheme's documented order, without separators or whitespace. Specify the prefix, byte order, significant bits and length for each supported hardware identifier scheme before release. Once assigned, never reinterpret a scheme or change the namespace. Do not include mutable metadata.

UUIDv5 hashes the 16 namespace bytes in network order followed by the UTF-8 canonical name using SHA-1, takes the first 16 digest bytes, then sets the version nibble to 5 and RFC variant bits to binary 10. Store and compare UUIDs as 16 unsigned bytes in network order; use the usual 8-4-4-4-12 lowercase hexadecimal representation for diagnostics and configuration. Java implementations shall not substitute Java's standard nameUUIDFromBytes method, which generates version 3.

### 10.3 Hardware implementation candidates

| Platform | Preferred identity source |
|---|---|
| PIC18F47Q43 | Factory-programmed Microchip Unique Identifier (MUI) in Device Information Area, transformed into UUIDv5 at startup |
| PIC16F18877 or other PIC lacking a verified suitable MUI | Host-generated UUIDv4 provisioned into protected EEPROM or reserved nonvolatile memory |
| Other MCU with reliable factory UID | UUIDv5 using a documented hardware identifier scheme |
| PC-based controller | UUIDv4 persisted in instance configuration |

For the PIC18F47Q43, the firmware should read the factory MUI using the supported program-memory table-read mechanism and calculate UUIDv5 once at initialization. Confirm the exact DIA address, meaningful identifier bits, byte order and manufacturer uniqueness caveats against the selected device datasheet and silicon revision before implementation. A factory-derived identity requires no EEPROM storage. A provisioned identity record should have validity metadata and integrity checking, be preserved across programming and resets, and never be silently regenerated on corruption. Invalid or missing identity shall prevent normal network participation until corrected.

### 10.4 Network use

Transmit the complete 16-byte UUID during discovery, registration, coordinator election, synchronization of coordinator identity, address assignment, conflict resolution and diagnostics. Routine traffic should use assigned compact local addresses (candidate 16-bit node IDs). The addressing protocol shall bind those addresses to full UUIDs and the current session; do not use a truncated UUID as the sole identity or arbitration key. Classic CAN requires fragmentation or a suitable multi-frame exchange for a full UUID; CAN FD can carry it in one frame subject to the final message format.

## 11. State consistency and message recovery

The application protocol shall account for dropped, duplicated, delayed, corrupted and reordered messages, device resets and network partitions.

- Use transport CRC plus application validation, sequence numbers, session IDs, state revisions, acknowledgments where needed and bounded retries.
- CAN acknowledgment is not proof of delivery to every receiver or successful application processing.
- Prefer absolute, idempotent commands (set speed, set function, set turnout position) over increment/toggle commands.
- Non-idempotent actions such as solenoid pulses require transaction IDs, duplicate suppression and local pulse limits.
- Maintain a bounded history of state changes; request missing revisions or a complete snapshot after extended disconnects.
- Validate snapshots in a secondary buffer before committing; reconcile updates arriving during snapshot transfer.
- Periodically compare state digests; reject stale sessions and revisions, including counter wraparound handling.
- Use heartbeat and authorization timeouts; prioritize emergency commands and bound traffic/retry storms.
- Do not substitute an arbitrary idle packet locally when other synchronized stations are transmitting a different packet.
- Define locomotive ownership, cab disconnect policy, emergency stop and stale command behavior explicitly. A power interruption is not proof that all rolling stock has stopped, particularly with keep-alive decoders.

## 12. Electrical protection and hardware guidelines

Assume external cables may be incorrectly assembled, disconnected, reversed, shorted or attached to the wrong port while powered. Define a measurable electrical fault envelope for each interface; unlimited miswiring immunity is not implied.

| Area | Preferred protection |
|---|---|
| Power input | Fuse/eFuse, reverse polarity, over/undervoltage and inrush protection |
| Data and timing | Fault-rated transceivers, ESD/TVS protection, appropriate termination and bias, powered-off high impedance |
| Cab ports | Independent current limiting and hot-plug protection where required |
| Regional/power interfaces | Galvanic isolation where ground differences or fault propagation warrant it |
| H-bridge | Hardware dead time, fast overcurrent shutdown, thermal sensing, inductive energy management |
| Processor | Brownout reset, independent watchdog, safe output defaults |

Evaluate every pin-to-pin short, supply-to-data fault, open reference ground, reverse cable, cross-port connection, ground potential difference, unpowered node and stuck transmitter within the specified fault envelope. Verify isolation power arrangements and return-current paths. Use protected branches or gateways to prevent a shorted shared bus from disabling the entire system where practical.

### Track output interlock

Track output shall remain disabled until valid coordinator/session, clock, packet preparation, sequence, phase/polarity, track authorization and local hardware health are established (or valid legacy input and applicable legacy authorization). Critical faults shall inhibit output independently of normal firmware execution. Re-enable only at an appropriate verified boundary.

An H-bridge disabled state must be evaluated for backfeeding through body diodes and adjacent powered districts; high impedance cannot simply be assumed. Consider reverse-current protection or output disconnect circuitry as required.

### Power station hardware baseline

Local oscillator; microcontroller with suitable communication and timing peripherals; differential timing receivers/transmitters; conventional DCC input; protected H-bridge; voltage/current/temperature sensing; hardware shutdown; watchdog; nonvolatile configuration; mode control and removable termination provisions; status indicators; protected network connectors. RailCom, occupancy and reversing features are candidates, not mandatory first-release capabilities.

## 13. Fault response and recovery

| Fault | Required behavior |
|---|---|
| Local track short | Rapid local shutdown; other districts continue where safe |
| Missing or invalid next packet | Inhibit affected output before waveform divergence; recover state |
| Clock or SYNC loss | Inhibit output promptly; verify synchronization before restart |
| Coordinator loss | Automatic election and controlled resynchronization |
| Conflicting masters | Inhibit affected outputs, release conflicting ownership and arbitrate |
| Network partition | Prevent unsafe independent track energization; contain fault |
| Cab disconnect | Other cabs continue; apply defined locomotive control-loss policy |
| Accessory communication loss | Enter device-specific safe state; prevent indefinite coil energization |
| Brownout or processor reset | Outputs disabled; rediscover and resynchronize |
| Corrupt configuration | Recover validated configuration or safe defaults |
| Failed firmware update | Recover previous valid image or protected recovery loader |

Use bounded, energy-limited automatic retries for recoverable shorts, with increasing delay and eventual lockout for persistent faults. Example retry delays: 100 ms, 250 ms, 500 ms, 1 s, 2 s. Do not repeatedly apply unrestricted power to a fault. Emergency stop shall take precedence over automatic recovery; restart policy must prevent unexpected movement.

### Preliminary timing targets (not specifications)

| Event | Candidate target |
|---|---|
| Severe overcurrent shutdown | 1–5 us, subject to power-stage SOA and testing |
| Clock-loss detection | 3–10 us at candidate clock rate |
| Invalid packet | Before affected transmission |
| Processor watchdog | 10–50 ms |
| Coordinator heartbeat | Example 10 ms interval, three missed announcements |
| Coordinator recovery | Example 20–100 ms, subject to ownership and state validation |
| Controller communications loss | 100–500 ms candidate |
| Cab communications loss | 250–1000 ms candidate |

Actual limits must be derived from electrical safety, protocol bandwidth, operating requirements and worst-case fault analysis. Safety checks take precedence over recovery speed.

## 14. Operator experience and diagnostics

Normal installation should require only connecting power, track and network cables, selecting AUTO or LEGACY, and inserting termination plugs where needed. Default configuration shall not require manual IDs, master selection or group configuration.

Suggested front-panel indicators: POWER, NETWORK, SYNC, MASTER and FAULT. MASTER is informational. Provide clear operator messages such as "Short circuit in East Yard" or "Power station timing connection lost"; do not claim a specific cable fault solely from a CAN bus-off indication.

Maintain bounded diagnostic logs with timestamp or monotonic time, event code, reset cause, master/session, packet sequence, measured voltage/current/temperature, error counters and recovery result. Advanced PC diagnostics should expose raw details and configuration without burdening ordinary users.

## 15. Firmware and software engineering

### 15.1 Implementation languages

- All microcontroller firmware shall be written in C, including application firmware, bootloaders, drivers, protocol handlers and embedded diagnostics. Prefer portable C for common logic and isolate device-specific registers, interrupts and peripherals behind hardware abstraction interfaces.
- All project-developed host-side application code shall be written in Java under `org.openrailfabric`, including layout controller software when hosted on a computer, operator/configuration applications, diagnostics, firmware programming and update tools, protocol generators, simulators and host-side tests.
- Use MPLAB X and XC8 as the preferred initial PIC development toolchain; JavaFX is a candidate for graphical host applications. External vendor programming tools may be invoked by Java applications. Build configuration, declarative protocol specifications and documentation are not application code.
- Maintain a common language-independent protocol specification and shared test vectors; generate C and Java definitions/codecs where practical, with explicit serialization rather than relying on native C structure layout.

### 15.2 General engineering guidelines

- Java software shall use the root package namespace `org.openrailfabric`; candidate subpackages include `.protocol`, `.identity`, `.controller`, `.cab`, `.config`, `.diagnostics` and `.ui`. Keep shared protocol and identity logic independent of the user interface and transport implementation.
- Separate hardware abstraction, transport, state management, scheduling, signaling and protection modules.
- Share protocol codecs, fault handling and test vectors across device types where practical.
- Keep hard real-time signaling independent of host operating-system scheduling.
- Use protected recovery loaders, validated firmware images, rollback where feasible, redundant configuration records and atomic writes.
- Firmware/configuration updates shall not automatically energize track on completion.
- Document message formats, byte order, units, state machines, timing limits, error codes and compatibility rules.
- Use automated unit, integration, simulation and hardware-in-loop tests; include reproducible firmware and hardware release information.
- Define trust and authorization boundaries for network/PC/wireless access; prevent unauthorized track power and firmware changes where applicable.

## 16. Standards and interoperability

Target applicable NMRA DCC electrical and communications standards (including S-9.1 and S-9.2 series). Evaluate the power station interface, RailCom and LCC/OpenLCB specifications as applicable. Investigate XpressNet for wired cab interoperability and JMRI/DCC-EX/WiThrottle interfaces for host integration. LocoNet and NCE interfaces may require separate adapters and are not assumed electrically compatible.

Verify current normative documents, connector pinouts, protocol versions and licensing before claiming compatibility. The custom internal protocol need not reproduce DCC waveform encoding. No compliance testing has yet been performed.

## 17. Validation and fault injection

Build a current-limited bench fixture with dummy loads and instrumented outputs before connecting actual rolling stock. Record test conditions, pass criteria and recovery behavior.

- [ ] All specified pin-to-pin shorts, reversed supply and supply-to-data faults
- [ ] Open ground, reversed cables, wrong-port connection and repeated hot plugging
- [ ] Unpowered devices, brownouts, resets and stuck transmitters
- [ ] Dropped, duplicated, delayed, reordered and corrupted application messages
- [ ] State snapshot interruption, revision mismatch and counter wraparound
- [ ] UUID generation against shared firmware/Java test vectors, byte order, version and variant bits
- [ ] Identity persistence across reprogramming, resets and power loss; missing/corrupt identity and duplicate UUID detection
- [ ] Single-node startup, simultaneous coordinator startup and late joins
- [ ] Coordinator reset, loss, conflicting IDs and former master return
- [ ] Network partition and reconnection, including controller restart and expired leases
- [ ] Clock/SYNC loss, timing skew, incorrect packet preparation and polarity mismatch
- [ ] Bridged adjacent districts, disabled-output backfeed and reverse-loop behavior
- [ ] Track shorts, overloads, inrush, thermal faults and bounded retries
- [ ] Emergency stop during failover, reconnect and firmware update
- [ ] Interrupted firmware/configuration updates and rollback
- [ ] Passive through-continuity with intermediate IPS units unpowered or reset
- [ ] Missing, excessive and incorrect termination; accidental passive loop connection
- [ ] Accidental Ethernet/PoE connection within defined fault envelope, including reference and termination faults
- [ ] Hub branch short, isolation, restart and reconnection; election across branches and worst-case timing skew
- [ ] Maximum supported network loading, cable length and sustained traffic
- [ ] Legacy interoperability and mixed-version behavior

## 18. Repository and licensing guidelines

Candidate repository organization:

```text
README.md
ARCHITECTURE.md
LICENSE
hardware/
firmware/
software/
protocol/
docs/
tests/
tools/
```

Publish editable schematics, PCB layouts, BOMs, mechanical source files, firmware/software source, build instructions, protocol specifications and test procedures. Keep implementation-specific details in their respective directories and link them from this architecture document.

Candidate licenses discussed: Apache-2.0 for software, CERN-OHL-S-2.0 for hardware and CC BY-SA for documentation. Final license selection, version and third-party compatibility remain open; this document does not itself grant a license.

## 19. Open engineering decisions

| Topic | Remaining work |
|---|---|
| Network | CAN vs CAN FD details, cab compatibility, segment limits, addressing, bandwidth, active hub implementation and future ring feasibility |
| Timing | Clock rate, SYNC semantics, packet duration, phase alignment, multi-group distribution and cutouts |
| Identity | Finalize hardware identifier scheme prefixes and encoding, PIC MUI validation, provisioning workflow and cross-platform test vectors |
| Election | Unique claim encoding, single-node operation, election window, session handling and hardware ownership |
| Partition safety | Authorization/fencing protocol, controller failure and restart, safe reconnection |
| Packet scheduling | Descriptor format, deterministic packet construction, digest, queue and refresh policies |
| Electrical | Connector selection, fault envelope, isolation, termination, voltage/current ratings and backfeed protection |
| User safety | Emergency stop, locomotive ownership, cab loss, automatic restart and legacy behavior |
| Hardware | MCU/timer or programmable logic, H-bridge topology and protection component selection |
| Interoperability | Verify standards, licensing and conformance tests |
| Project | Domain and GitHub organization availability, licenses, repository layout and release milestones |

## 20. Suggested implementation sequence

1. Specify core message model, device identity, state ownership and fault policies.
2. Prototype one intelligent power station with protected output and verified DCC generation.
3. Prototype two stations with common timing, automatic election and packet verification using dummy loads.
4. Validate failover, partition handling, bridged districts and electrical fault protection before expanding.
5. Implement wired cabs, discovery and operator diagnostics.
6. Add legacy interoperability, active coordinator bus hubs, regional gateways and accessory/feedback nodes.
7. Validate large-layout scaling and optional wireless/advanced features; evaluate redundant ring support only after baseline validation.

## 21. Governing principle

The system shall hide distributed-control complexity from the operator without hiding faults that require attention. Local failures should remain local, recovery should be automatic when safe, and no device should energize an output whose state or authority it cannot verify.

DCC is an output protocol. The internal system is a distributed model railroad control architecture.
