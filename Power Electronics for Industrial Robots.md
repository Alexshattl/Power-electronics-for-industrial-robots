# Power Electronics for Industrial Robots

Theory, components, and electrical connection diagrams.

Articulated robots · Cobots · SCARA · Delta · Linear (gantry) · AGV

This manual explains how power is connected, protected, and regulated in six families of industrial robots. Each chapter includes the power circuit, the control and safety circuit in ladder format, the component list, and the theory behind each choice.

> [!WARNING]
> **Notice.** The diagrams are conceptual and the values are indicative. They do not replace the connection manual from the robot, drive, and controller manufacturer. Work in cabinets with mains voltage must be performed by qualified personnel, and the safety chain must be validated according to the applicable standards (ISO 13849, IEC 60204-1, ISO 10218).

## Table of contents

1. [How to read the diagrams](#1-how-to-read-the-diagrams)
2. [Theory: the power chain](#2-theory-the-power-chain)
3. [Articulated robot (6 axes)](#3-articulated-robot-6-axes)
4. [Cobot (collaborative robot)](#4-cobot-collaborative-robot)
5. [SCARA robot](#5-scara-robot)
6. [Delta robot (parallel)](#6-delta-robot-parallel)
7. [Linear robot (Cartesian gantry)](#7-linear-robot-cartesian-gantry)
8. [AGV / AMR (autonomous vehicle)](#8-agv--amr-autonomous-vehicle)
9. [Sizing and best practices](#9-sizing-and-best-practices)
10. [Comparative summary](#10-comparative-summary)

---

## 1. How to read the diagrams

All power circuits follow the same convention: energy enters at the top, flows down through the protection and conversion chain, and reaches the motors at the bottom. The colors indicate the circuit type, and the symbols follow the logic of electrical cabinet schematics.

| Element | Meaning | Reference |
|---|---|---|
| Brick-red line | Power circuit (AC mains or DC bus) | Q1, F1, K1, U1, A1… |
| Green line | 24 V DC control and supply | G1, A3, YB, B |
| Dashed yellow line | Safety chain (in the ladder diagram) | S1, S2, KS1 |
| Dashed green line | Protective earth (PE) | Cabinet PE bar |
| Three oblique strokes | Three-phase connection drawn as a single line | Motor cable U-V-W |
| Contact with a vertical stroke at the end | Normally closed (NC) contact | S2, K1 mirror |
| Yellow mushroom head on a contact | Emergency stop with latching | S1 |

The reference letters are the usual ones: **Q** for power switches, **F** for fuses, **K** for contactors and relays, **KS** for safety relays, **G** for power supplies, **U** for converters, **A** for modules such as drives and controllers, **M** for motors, **YB** for brakes, **R** for resistors, **C** for capacitors, and **D** for diodes.

> The original illustrations are not reproduced here as images. In this version the power circuits are redrawn as simplified Mermaid diagrams (GitHub renders them natively) and the ladder diagrams are written as tables, one row per rung.

## 2. Theory: the power chain

Electrically, an industrial robot is a chain of blocks that converts energy from the mains (or a battery) into controlled mechanical torque, while always retaining the ability to cut that energy safely. Each block solves a different problem.

### 2.1 Mains input and protection

The main switch Q1 isolates the whole equipment from the mains and allows it to be locked out with a padlock during maintenance. The fuses or the miniature circuit breaker F1 protect against short circuits and overloads of the supply cable; they are selected for the continuous current of the whole assembly, not for the motor peaks. The EMC filter FL1 attenuates the high-frequency noise that the converters feed back into the mains and prevents mains noise from reaching the controller.

- **Three-phase 400 V:** articulated robots, gantries, and large cells. Bus voltage after rectification: 400 V · √2 ≈ 565 V DC.
- **Single-phase 230 V:** small SCARA robots, cobots, and light deltas. Bus: 230 V · √2 ≈ 325 V DC.
- **Low-voltage DC (24–60 V):** cobots and AGVs. Simpler to certify, but with higher currents for the same power.

### 2.2 Main contactor

Contactor K1 is the element that actually removes power from the drives. It is not commanded by software: it is controlled by the safety chain through a safety relay. It has a normally closed mirror auxiliary contact that returns to the chain: if the main contacts weld, the mirror contact does not close and the system does not allow a reset.

### 2.3 Rectification, DC bus, and precharge

The drives work from a direct-current bus. A diode rectifier converts the mains to DC, and the bus capacitors smooth it and store energy. A discharged capacitor is equivalent to a short circuit at the moment of switch-on, so the power module includes a precharge: a resistor limits the initial current until the bus reaches almost its final voltage, and then a contactor bypasses it. After power is cut, the bus retains dangerous voltage for minutes. For this reason a discharge resistor is installed, and the cabinets carry a warning to wait before opening them.

### 2.4 Drives, motors, and encoders

Each axis has a servo drive: a three-phase inverter that, from the DC bus, generates variable voltages and currents for the permanent-magnet synchronous motor (BLDC/PMSM). Field-oriented control (FOC) regulates torque through the current of each phase and closes the current, speed, and position loops using the encoder signal. The motor cable is shielded, and its braid is grounded at both ends to contain the noise generated by high-frequency switching.

### 2.5 Braking and regeneration

When an axis brakes or lowers a load, the motor behaves as a generator and returns energy to the bus, whose voltage rises. If this is not managed, the drive trips on overvoltage. There are three solutions:

- **Sharing the bus:** the energy of an axis that is braking feeds another that is accelerating. It is the most efficient solution and the reason for using a common bus.
- **Chopper and braking resistor:** a transistor connects a resistor to the bus when the voltage exceeds a threshold and dissipates the excess as heat. The resistor is sized for the energy of the worst-case braking, not for the average power: E = ½ · J · ω².
- **Regenerative supply:** an active bridge returns the energy to the mains. It is the option for large installations with frequent braking.

In an AGV the battery itself absorbs the regeneration, but the BMS may reject it if the battery is full or cold. For this reason a clamp or chopper is added on the bus.

### 2.6 24 V supply and distribution

The control logic, inputs and outputs, encoders, brakes, and fieldbuses operate at 24 V DC. Supply G1 is connected upstream of the main contactor, so the controller stays alive when power is cut and can diagnose and communicate. The motor brakes are power-off (fail-safe) type: they release when 24 V is applied and engage when it is lost.

### 2.7 Safety: STO and redundant chain

The Safe Torque Off (STO, IEC 61800-5-2) function prevents the drive from generating torque without needing to open the contactor. The STO inputs are wired from the safety relay. The chain (emergency stop, doors, scanners) is dual-channel: two independent circuits that the relay compares. A discrepancy between channels or a welded contact is detected and blocks the reset. This principle is that of categories 3 and 4 of the ISO 13849 standard.

### 2.8 Grounding and electromagnetic compatibility

- A single PE bar in the cabinet; all chassis, filters, drives, and cable shields are connected to it with short conductors.
- Physically separate power cables from signal cables and cross them at 90°.
- Connect the motor cable shield 360° with a clamp, not with a pigtail.
- Keep the high-current bus loops short and flat.

### 2.9 Start-up sequence

1. Main switch Q1 is closed. The 24 V supply starts, and with it the controller.
2. The safety relay checks the two channels (stop, doors, scanner) and waits for the reset.
3. With safety active and the mirror contact at rest, main contactor K1 is closed.
4. The power module precharges the bus and then bypasses the precharge resistor.
5. The controller enables the drives (STO active, no fault).
6. When the drive confirms it is ready, the brakes are released and the robot can move.
7. On a stop or a fault: the enable is removed, the brakes engage, the contactor opens, and the bus is discharged.

## 3. Articulated robot (6 axes)

The classic industrial articulated robot, with a 10 to 20 kg payload, is powered from three-phase 400 V from a control cabinet separate from the arm. It is the reference architecture: the mains input, the rectifier, and a common DC bus for the six axes, with a braking chopper to dissipate the energy returned by the motors.

### Power circuit

```mermaid
flowchart TD
    MAINS["3 × 400 V AC · 50 Hz"] --> Q1["Q1 · Main switch<br/>3P, lockable"]
    Q1 --> F1["F1 · gG fuses"]
    F1 --> FL1["FL1 · EMC filter<br/>RFI + varistor"]
    FL1 --> G1["G1 · 24 V supply<br/>AC/DC 480 W"]
    FL1 --> K1["K1 · Main contactor<br/>3P, AC-3"]
    G1 --> CTRL["A3 · Controller"]
    G1 --> BR["YB1-6 · Brakes"]
    G1 --> ENC["B · Encoders, I/O"]
    K1 --> U1["U1 · Rectifier<br/>+ precharge K2, R"]
    U1 --> BUS["DC bus ≈ 565 V DC · C1"]
    BUS --> A1["A1 · Drives J1-J3<br/>servo, STO input"]
    BUS --> A2["A2 · Drives J4-J6<br/>servo, STO input"]
    BUS --> A4["A4 · Braking chopper"]
    A1 --> M13["M1-M3"]
    A2 --> M46["M4-M6"]
    A4 --> R1["R1 · Braking resistor<br/>thermostat → STO"]
```

*Figure 1. Power circuit of the 6-axis articulated robot (400 V AC). Shielded motor cables, braid to PE at both ends.*

### Components

| Ref. | Component | Function | Indicative value |
|---|---|---|---|
| Q1 | Main switch 3P | Isolate and lock out the equipment | 3P, 32 A |
| F1 | gG fuses | Protect the input cable | 25 A |
| FL1 | EMC filter | Attenuate noise toward the mains | 3 × 400 V, 25 A |
| K1 | Main contactor | Cut power to the drives | AC-3, 25 A |
| U1 | Rectifier with precharge | Generate the DC bus without a current spike | ≈ 565 V DC |
| C1, R2 | Capacitors and discharge | Smooth the bus and discharge it at power-off | depending on power |
| G1 | 24 V supply | Control, brakes, and encoders | 24 V, 20 A |
| A1, A2 | 3-axis servo drives | Generate motor current, STO | 1–3 kW per axis |
| A4, R1 | Chopper and braking resistor | Dissipate regeneration | depending on braking energy |
| M1–M6 | Servo motors with encoder and brake | Move the axes | BLDC/PMSM |

The two drive groups share the bus. When axis 2 decelerates and returns energy, axis 3 can consume it; only the excess reaches chopper A4, which connects resistor R1 when the bus voltage exceeds the threshold. R1 has a thermostat wired into the safety chain: if the resistor overheats, the robot stops.

### Control and safety

The control diagram shows the logical order: the two-channel safety chain feeds relay KS1, KS1 allows K1 to close (with a check of the mirror contact), enables STO on the drives, and only then are the brakes released.

| Rung | Elements (+24 V → 0 V) | Function |
|---|---|---|
| 1 | S1 (emergency stop) – S2 (doors, channel 1) → KS1 | Channel 1 of the safety chain: emergency stop and access protection in series. |
| 2 | S1' (2nd contact) – S2' (doors, channel 2) → KS1 | Redundant channel 2, wired separately: detects short circuits and single-channel faults. |
| 3 | KS1 13-14 – K1 mirror (reset, not welded) → contactor K1 | With KS1 active and the mirror contact at rest, closes main contactor K1. |
| 4 | KS1 23-24 → STO A1-A2 (enable) | Enables the STO function of the drives; when it opens, the drives cut torque. |
| 5 | RDY (drive ready) – PLC (brake command) → brakes | Releases the brakes only with the drive enabled and no fault. |
| 6 | R1 TH (thermostat) → PLC alarm | If the braking resistor thermostat opens, it alerts the PLC and the enable is removed. |

*Figure 2. Control and safety of the articulated robot (ladder diagram, 24 V DC).*

### Design points

- Size the braking resistor for the energy of the worst-case braking (E = ½·J·ω²), not for the average power.
- Leave a 20–30 % margin on the 24 V supply for brakes and expansion.
- Verify the bus discharge time before opening the cabinet.

## 4. Cobot (collaborative robot)

Cobots work alongside people, so they are designed for low voltage (48 V DC is typical). A power supply converts the 230 V mains to 48 V, and the drivers reside inside each joint. Safety is based on limiting force and speed, not just on protecting with fences.

### Power circuit

```mermaid
flowchart TD
    MAINS["230 V AC single-phase · 50 Hz"] --> Q1["Q1 · Main switch<br/>2P, 16 A"]
    Q1 --> F1["F1 · gG fuses"]
    F1 --> FL1["FL1 · EMC filter<br/>RFI + varistor"]
    FL1 --> G1["G1 · 48 V supply<br/>AC/DC 600 W"]
    G1 --> K1["K1 · DC contactor / eFuse<br/>2P, safe cut-off"]
    K1 --> BUS["48 V DC bus · C1 + D1 clamp"]
    BUS --> A1["A1 · Drivers J1-J3<br/>FOC in the joint"]
    BUS --> A2["A2 · Drivers J4-J6<br/>FOC in the joint"]
    BUS --> U2["U2 · DC/DC 48 → 24 V"]
    A1 --> M13["M1-M3 + brakes YB"]
    A2 --> M46["M4-M6 + brakes YB"]
    U2 --> A3["A3 · Controller<br/>gripper, sensors"]
```

*Figure 3. Power circuit of the cobot (230 V AC → 48 V DC). Low voltage (≤ 60 V DC): no direct-contact risk; safety by force limitation.*

### Components

| Ref. | Component | Function | Indicative value |
|---|---|---|---|
| Q1, F1 | 2P switch and fuses | Isolate and protect the input | 16 A |
| FL1 | Single-phase EMC filter | Attenuate noise | 230 V, 10 A |
| G1 | 48 V supply | Generate the low-voltage bus | 48 V, 600 W |
| K1 | DC contactor or eFuse | Safely cut the bus | 48 V, 20 A |
| C1 | Bus capacitors | Cover acceleration peaks | depending on peak current |
| D1 | TVS diode or active clamp | Limit regeneration overvoltage | 58–60 V |
| A1, A2 | Joint drivers (FOC) | Torque control of each motor | BLDC, 48 V |
| U2 | DC/DC converter 48 → 24 V | Power the controller and tool | 24 V, 5–10 A |
| M1–M6 | BLDC motors with brake and encoder | Move the joints | integrated |

At 48 V the same power requires more current than at 400 V, so cable cross-section and bus capacitance are critical. The power supply must be sized for the acceleration peak, not the average power, or else reinforced with capacitors. Regeneration raises the bus voltage: clamp D1 (or an active chopper) keeps it below the drivers' limit, normally below 60 V.

### Control and safety

The safety unit also monitors force and speed. If the configured limit is exceeded, it removes the enable from all six joints; the brakes engage when 24 V is lost.

| Rung | Elements (+24 V → 0 V) | Function |
|---|---|---|
| 1 | S1 (emergency stop) – S2 (protective stop, channel 1) → KS1 | Channel 1 of the safety chain: emergency stop and access protection in series. |
| 2 | S1' (2nd contact) – S2' (protective stop, channel 2) → KS1 | Redundant channel 2, wired separately: detects short circuits and single-channel faults. |
| 3 | KS1 13-14 – K1 mirror (reset, not welded) → contactor K1 | With KS1 active and the mirror contact at rest, closes main contactor K1. |
| 4 | KS1 23-24 → STO J1-J6 (enable) | Enables the STO function of the drives; when it opens, the drives cut torque. |
| 5 | RDY (drive ready) – PLC (brake command) → YB1-6 | Releases the brakes of the six joints only with the 48 V bus present and the joints enabled. |
| 6 | F lim. (force/speed limit) → KS1 IN | The safety unit monitors force and speed; if the limits are exceeded, it stops the robot. |

*Figure 4. Control and safety of the cobot (ladder diagram, 24 V DC).*

### Design points

- Keeping the bus voltage below 60 V DC eliminates the risk of direct contact, but not the need to validate safety.
- The contactor on the DC side must be rated to break direct current (the arc does not extinguish at the zero crossing).
- Force limiting is validated by measurement according to ISO/TS 15066.

## 5. SCARA robot

The SCARA (four axes: two horizontal rotations, one Z axis, and one wrist rotation) usually integrates everything in a single cabinet next to the base. It operates on single-phase 230 V, with a bus of ≈ 325 V DC. The Z axis is vertical, so it has a holding brake.

### Power circuit

```mermaid
flowchart TD
    MAINS["230 V AC single-phase · 50 Hz"] --> Q1["Q1 · Main switch<br/>2P, 16 A"]
    Q1 --> F1["F1 · gG fuses"]
    F1 --> FL1["FL1 · EMC filter<br/>RFI + varistor"]
    FL1 --> G1["G1 · 24 V supply<br/>AC/DC 240 W"]
    FL1 --> K1["K1 · Main contactor<br/>2P, AC-3"]
    G1 --> A3["A3 · Controller"]
    G1 --> YB3["YB3 · Z-axis brake"]
    G1 --> ENC["B · Encoders, I/O"]
    K1 --> U1["U1 · Rectifier<br/>+ precharge K2, R"]
    U1 --> BUS["DC bus ≈ 325 V DC · C1"]
    BUS --> A1["A1 · Axes J1, J2<br/>servo, STO input"]
    BUS --> A2["A2 · Axes J3 Z, J4<br/>servo, STO input"]
    BUS --> A4["A4 · Chopper<br/>internal"]
    A4 --> R1["R1 · Regen. resistor<br/>internal / external"]
    A1 --> M12["M1, M2"]
    A2 --> M34["M3 Z, M4"]
```

*Figure 5. Power circuit of the SCARA (230 V AC single-phase). Cabinet integrated in the base: power and control in the same enclosure.*

### Components

| Ref. | Component | Function | Indicative value |
|---|---|---|---|
| Q1, F1 | 2P switch and fuses | Isolate and protect | 16 A |
| FL1 | Single-phase EMC filter | Attenuate noise | 230 V, 10 A |
| K1 | 2P main contactor | Cut power | AC-1/AC-3, 16 A |
| U1 | Rectifier with precharge | DC bus | ≈ 325 V DC |
| G1 | 24 V supply | Control and Z-axis brake | 24 V, 10 A |
| A1, A2 | Servo amplifiers (2 axes each) | Control of the four axes | 100–750 W per axis |
| A4, R1 | Chopper and regeneration resistor | Dissipate energy | internal or external |
| YB3 | Z-axis brake | Hold the vertical load | 24 V DC, engages when de-energized |

The SCARA kinematics make axes J1 and J2 move high inertias with short, frequent movements, so the energy sharing over the bus and the regeneration resistor directly affect cycle time. The Z axis bears a constant vertical load: the brake must engage when 24 V is lost and release only with the drive enabled.

### Control and safety

The control structure is the same as in the articulated robot. The Z brake (YB3) is released only when the drive indicates it is ready.

| Rung | Elements (+24 V → 0 V) | Function |
|---|---|---|
| 1 | S1 (emergency stop) – S2 (cell door, channel 1) → KS1 | Channel 1 of the safety chain: emergency stop and access protection in series. |
| 2 | S1' (2nd contact) – S2' (cell door, channel 2) → KS1 | Redundant channel 2, wired separately: detects short circuits and single-channel faults. |
| 3 | KS1 13-14 – K1 mirror (reset, not welded) → contactor K1 | With KS1 active and the mirror contact at rest, closes main contactor K1. |
| 4 | KS1 23-24 → STO A1-A2 (enable) | Enables the STO function of the drives; when it opens, the drives cut torque. |
| 5 | RDY (drive ready) – PLC (brake command) → YB3 | Releases the Z-axis brake only with the drive enabled; when 24 V is lost, the brake engages. |

*Figure 6. Control and safety of the SCARA (ladder diagram, 24 V DC).*

### Design points

- With single-phase supply, the input current is high for the power: check the miniature circuit breaker and the cable.
- A Z axis without a brake can fall when the power is disconnected.

## 6. Delta robot (parallel)

The delta is a fast parallel robot for pick-and-place on a conveyor. It has three lightweight arms driven by servo motors and an optional fourth rotation at the wrist. It is powered by a multi-axis servo drive that shares an internal bus, and is accompanied by vision and a conveyor encoder.

### Power circuit

```mermaid
flowchart TD
    MAINS["230/400 V AC · 50/60 Hz"] --> Q1["Q1 · Main switch<br/>3P, 16 A"]
    Q1 --> F1["F1 · gG fuses"]
    F1 --> FL1["FL1 · EMC filter<br/>RFI + varistor"]
    FL1 --> G1["G1 · 24 V supply<br/>AC/DC 240 W"]
    FL1 --> K1["K1 · Main contactor<br/>3P, AC-3"]
    G1 --> A3["A3 · Control + vision"]
    G1 --> B1["B1 · Camera"]
    G1 --> B2["B2 · Conveyor encoder"]
    K1 --> U1["U1 · Rectifier<br/>+ precharge K2, R"]
    U1 --> BUS["DC bus ≈ 565 V DC · C1"]
    BUS --> A1["A1 · Multi-axis servo drive 4 axes<br/>STO · shared internal bus"]
    BUS --> A2["A2 · Braking module"]
    A2 --> R1["R1 · Braking resistor"]
    A1 --> M13["M1-M3 · Delta arms"]
    A1 --> M4["M4 · Wrist / rotation axis"]
```

*Figure 7. Power circuit of the delta robot (230/400 V AC). Low-inertia motors: short, shielded cable, braid to PE at both ends.*

### Components

| Ref. | Component | Function | Indicative value |
|---|---|---|---|
| Q1, F1, FL1 | Switch, fuses, and filter | Protected input | 16 A |
| K1 | Main contactor | Cut power | AC-3, 16 A |
| U1 | Rectifier with precharge | DC bus | ≈ 565 V DC |
| A1 | Multi-axis servo drive (4 axes) | Control arms and wrist, STO | 400–750 W per axis |
| A2, R1 | Braking module and resistor | Dissipate regeneration | depending on cycle |
| G1 | 24 V supply | Control, camera, and conveyor encoder | 24 V, 10 A |
| B1, B2 | Camera and conveyor encoder | Synchronize the pick and place | 24 V |

The delta's movements are very short and of high acceleration: the consumption is pulsed, with peaks well above the average power. The bus must have enough capacitance to absorb those peaks, and the braking resistor is sized for the energy of the most demanding deceleration. The motors have low inertia, and the cables must be short and shielded.

### Control and safety

The delta has no mechanical brakes on the arms: the holding torque is provided by the servo with STO deactivated. The safety chain is concentrated on the cell door.

| Rung | Elements (+24 V → 0 V) | Function |
|---|---|---|
| 1 | S1 (emergency stop) – S2 (cell door, channel 1) → KS1 | Channel 1 of the safety chain: emergency stop and access protection in series. |
| 2 | S1' (2nd contact) – S2' (cell door, channel 2) → KS1 | Redundant channel 2, wired separately: detects short circuits and single-channel faults. |
| 3 | KS1 13-14 – K1 mirror (reset, not welded) → contactor K1 | With KS1 active and the mirror contact at rest, closes main contactor K1. |
| 4 | KS1 23-24 → STO A1 (enable) | Enables the STO function of the drives; when it opens, the drives cut torque. |
| 5 | RDY (drive ready) – PLC (run command) | Run condition: drive ready and PLC command; no brakes on the arms (holding torque provided by the servo). |

*Figure 8. Control and safety of the delta (ladder diagram, 24 V DC).*

### Design points

- Power the camera from a filtered 24 V branch to avoid interference.
- Synchronize the conveyor encoder with the motion controller: it is part of the tracking accuracy.

## 7. Linear robot (Cartesian gantry)

The Cartesian gantry uses perpendicular linear axes (X, Y, Z) and often a tool or gripper. Each axis has its own drive, and all share a DC bus fed by a regenerative module, so the braking energy is returned to the mains.

### Power circuit

```mermaid
flowchart TD
    MAINS["3 × 400 V AC · 50 Hz"] --> Q1["Q1 · Main switch<br/>3P, lockable"]
    Q1 --> F1["F1 · gG fuses"]
    F1 --> FL1["FL1 · EMC filter<br/>RFI + varistor"]
    FL1 --> G1["G1 · 24 V supply<br/>AC/DC 480 W"]
    FL1 --> K1["K1 · Main contactor<br/>3P, AC-3"]
    G1 --> A5["A5 · PLC"]
    G1 --> YB3["YB3 · Z-axis brake"]
    G1 --> LS["S, B · Limit switches"]
    K1 --> U1["U1 · Regenerative supply<br/>choke + filter + IGBT"]
    U1 --> BUS["Shared bus ≈ 565 V DC · C1<br/>braking energy returns to the mains"]
    BUS --> A1["A1 · X axis · STO"]
    BUS --> A2["A2 · Y axis · STO"]
    BUS --> A3["A3 · Z axis · STO"]
    BUS --> A4["A4 · Tool · STO"]
    A1 --> M1["M1"]
    A2 --> M2["M2"]
    A3 --> M3["M3"]
    A4 --> M4["M4"]
```

*Figure 9. Power circuit of the Cartesian gantry (400 V AC). One drive per axis, all on the same DC bus; STO wired from the safety relay.*

### Components

| Ref. | Component | Function | Indicative value |
|---|---|---|---|
| Q1, F1, FL1 | Switch, fuses, and filter | Protected input | 3P, 16–32 A |
| K1 | Main contactor | Cut power | AC-3 |
| U1 | Regenerative supply | Rectify and return energy to the mains | with choke and filter |
| A1–A4 | X, Y, Z, and tool drives | One drive per axis, STO | 0.4–3 kW |
| G1 | 24 V supply | PLC, brakes, and limit switches | 24 V, 20 A |
| YB3 | Z-axis brake | Hold the vertical axis | 24 V DC |
| S3, S4 | Safety limit switches | Prevent collision with the end stop | in safety chain |

With several axes moving simultaneously, the energy returned by one axis is used by another through the common bus. If there is still a surplus, the regenerative module returns it to the mains and no braking resistor is needed. The vertical Z axis has a brake, and the corresponding drive must have a brake output and STO.

### Control and safety

In addition to the usual chain, the safety limit switches are included in series: if they are tripped, the enable is removed.

| Rung | Elements (+24 V → 0 V) | Function |
|---|---|---|
| 1 | S1 (emergency stop) – S2 (limit switches, channel 1) → KS1 | Channel 1 of the safety chain: emergency stop and access protection in series. |
| 2 | S1' (2nd contact) – S2' (limit switches, channel 2) → KS1 | Redundant channel 2, wired separately: detects short circuits and single-channel faults. |
| 3 | KS1 13-14 – K1 mirror (reset, not welded) → contactor K1 | With KS1 active and the mirror contact at rest, closes main contactor K1. |
| 4 | KS1 23-24 → STO A1-A4 (enable) | Enables the STO function of the drives; when it opens, the drives cut torque. |
| 5 | RDY (drive ready) – PLC (brake command) → YB3 | Releases the Z-axis (vertical) brake only with the drive enabled; on loss of 24 V or STO, the brake drops and holds. |
| 6 | S3 (Z limit) – S4 (X/Y limit) → KS1 IN | Safety limit switches in series with the chain: if they are reached, the enable is removed. |

*Figure 10. Control and safety of the gantry (ladder diagram, 24 V DC).*

### Design points

- A regenerative module requires a stable grid; check the mains quality and the protection against dips.
- Linear or belt-driven motors with very little friction need properly sized dynamic braking.

## 8. AGV / AMR (autonomous vehicle)

An autonomous vehicle has no mains: the energy comes from a 48 V battery. The design includes the BMS, the charger, a main contactor controlled by safety, the bus precharge, and DC/DC converters for the computer and sensors.

### Power circuit

```mermaid
flowchart TD
    X1["X1 · Charger<br/>charging port"] --> K2["K2 · Charging contactor"]
    K2 --> GB1["GB1 · Battery<br/>48 V LiFePO₄ + BMS"]
    GB1 --> F1["F1 · Class T fuse"]
    F1 --> RS1["RS1 · Shunt<br/>current measurement"]
    RS1 --> K1["K1 · Main contactor<br/>1P, safety-actuated"]
    RS1 --> K3["K3 + R3 · Precharge"]
    K1 --> BUS["48 V DC bus · C1 + D1 clamp"]
    K3 --> BUS
    BUS --> A1["A1 · Left drive<br/>servo, STO"]
    BUS --> A2["A2 · Right drive<br/>servo, STO"]
    BUS --> U2["U2 · DC/DC 48 → 24 V"]
    BUS --> U3["U3 · DC/DC 48 → 12 V"]
    A1 --> M1["Left motor + brake YB"]
    A2 --> M2["Right motor + brake YB"]
    U2 --> A3["A3 · Industrial PC<br/>navigation + safety I/O"]
    U3 --> B["B · Sensors<br/>cameras, Wi-Fi"]
```

*Figure 11. Power circuit of the AGV (48 V battery). Regeneration: if the BMS rejects current (battery full or cold), D1 / chopper limits the bus voltage.*

### Components

| Ref. | Component | Function | Indicative value |
|---|---|---|---|
| GB1 | 48 V LiFePO₄ battery with BMS | Energy source and cell protection | depending on runtime |
| F1 | Class T fuse | Pack short-circuit protection | fast, high breaking capacity |
| K1 | Main contactor | Power cut via the safety chain | 48 V, 100–200 A |
| R3, K3 | Precharge | Charge the bus without spark or spike | power resistor |
| K2, X1 | Charging contactor and charger | Charge the battery | depending on charger |
| RS1 | Shunt resistor | Measure the current | low resistance |
| C1, D1 | Capacitors and clamp | Stabilize the bus and limit overvoltage | 58–60 V |
| A1, A2 | Left/right traction drives | Wheel control, STO | BLDC 48 V |
| U2, U3 | DC/DC 48 → 24 V and 48 → 12 V | Computer, sensors, Wi-Fi | depending on consumption |

The battery with BMS protects the cells, but BMS disconnection cannot be the only safety path: contactor K1 is opened by the safety controller with the laser scanner. When braking, regeneration charges the battery; if it is full or cold, the BMS rejects that current, and clamp D1 (or a chopper) keeps the bus voltage within safe limits. The sensitive 12 V branches (cameras, lidar) are powered with filtered converters, isolated from the drive noise.

### Control and safety

The laser scanner provides two safety outputs (OSSD1 and OSSD2) that form the two channels. The BMS gives permission to close the contactor, and a charger contact prevents traction while charging.

| Rung | Elements (+24 V → 0 V) | Function |
|---|---|---|
| 1 | S1 (emergency stop) – LID (lidar OSSD1, channel 1) → KS1 | Channel 1: emergency stops and the laser scanner protective field (OSSD1 output). |
| 2 | S1' (2nd contact) – LID' (lidar OSSD2, channel 2) → KS1 | Redundant channel 2: second scanner output (OSSD2) and second stop contact. |
| 3 | KS1 13-14 – K1 mirror (reset, not welded) → contactor K1 | With safety active, closes the battery main contactor K1. |
| 4 | KS1 23-24 → STO left/right drives | Enables STO of the two traction drives; when it opens, the wheels lose torque and the brakes engage. |
| 5 | K2 (not charging) – RDY (drive ready) → YB brakes | Prevents traction while charging contactor K2 is closed; releases the brakes with the drive ready. |
| 6 | BMS OK (no alarm) → K1 EN (permission) | The BMS gives permission to close only if cell voltage, current, and temperature are correct. |

*Figure 12. Control and safety of the AGV (ladder diagram, 24 V DC).*

### Design points

- The short-circuit current of a battery is very high: the fuse and the contactor must have adequate breaking capacity.
- Always precharge the bus: closing the contactor onto discharged capacitors produces an arc that damages the contacts.
- Document the behavior on low battery: controlled stop, not an abrupt cutoff.

## 9. Sizing and best practices

### 9.1 Power budget

The peak power of the motors that can move at the same time is summed, and a 20–30 % margin is added. Cables and fuses are calculated for the continuous current; the drives, for the peak current; and the 24 V supply, for the simultaneous consumption of logic, brakes, and sensors plus the margin.

### 9.2 Braking resistor

The energy to be dissipated in a braking event is E = ½ · J · ω², where J is the total reflected inertia and ω the angular velocity. From that energy, the portion absorbed by the bus (capacitors) or shared among axes is subtracted. The resistor must withstand that energy in each cycle, and its average power depends on the braking frequency.

### 9.3 Capacitor bus energy

The stored energy is E = ½ · C · V². A 565 V bus with 2 mF stores about 320 J, and at 48 V with the same capacitance only about 2.3 J. For this reason, high-voltage buses require careful discharge and precharge.

### 9.4 Pre-energization checklist

- [ ] Ground continuity from the PE bar to all chassis, filters, and shields.
- [ ] Safety chain wired through two independent channels and each element tested.
- [ ] Mirror contact of K1 connected and checked.
- [ ] Direction of rotation and polarity of brakes and encoders.
- [ ] Bus discharge time verified and labeled.
- [ ] Cable marking, updated diagram, and signed documentation.

### 9.5 Reference standards

| Standard | Application |
|---|---|
| IEC 60204-1 | Electrical equipment of machines: protection, colors, diagrams, and wiring |
| ISO 10218-1/-2 | Safety of industrial robots and their cells |
| ISO/TS 15066 | Collaborative robots: force and pressure limits |
| ISO 13849-1 | Safety-related parts of control systems (categories, PL) |
| IEC 61800-5-2 | Safety functions of electric drives (STO) |
| IEC 61800-3 | Electromagnetic compatibility of drives |
| ISO 3691-4 | Driverless industrial trucks (AGV) |

## 10. Comparative summary

| Robot | Input | Bus | Braking | Distinguishing feature |
|---|---|---|---|---|
| Articulated | 3 × 400 V AC | ≈ 565 V DC | Chopper and resistor | Common bus, STO per drive |
| Cobot | 230 V → 48 V | 48 V DC | Clamp D1 | Limited force and speed |
| SCARA | 230 V AC | ≈ 325 V DC | Internal resistor | Integrated cabinet, brake on Z |
| Delta | 230/400 V AC | ≈ 565 V DC | Braking module | Multi-axis drive, vision, and conveyor |
| Linear | 3 × 400 V AC | ≈ 565 V DC | Regenerative to mains | One drive per axis, limit switches |
| AGV | 48 V battery | 48 V DC | Battery and clamp D1 | BMS, charging, and laser scanner |

**To continue:** with the specific robot model (voltage, motors, peak currents), one can move from these conceptual diagrams to a bill of materials with part numbers, cable cross-sections, and fuse ratings.


