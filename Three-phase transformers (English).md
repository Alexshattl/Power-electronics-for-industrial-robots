# Three-phase transformers
 
Uses, connections and operation.
 
## Table of contents
 
1. [What they are and what they are used for](#1-what-they-are-and-what-they-are-used-for)
2. [Construction](#2-construction)
3. [Winding connections](#3-winding-connections)
   - [3.1 Star–star (Yy)](#31-starstar-yy)
   - [3.2 Delta–delta (Dd)](#32-deltadelta-dd)
   - [3.3 Star–delta (Yd)](#33-stardelta-yd)
   - [3.4 Delta–star (Dy)](#34-deltastar-dy)
4. [Applications in automated and robotic spaces](#4-applications-in-automated-and-robotic-spaces)
5. [Comparative summary](#5-comparative-summary)
6. [Vector group and parallel operation](#6-vector-group-and-parallel-operation)
 
---
 
## 1. What they are and what they are used for
 
A three-phase transformer transfers energy between two three-phase networks at different voltages without changing the frequency. It is used in four main areas:
 
- **Transmission:** they step the voltage up at the power station output (for example, from 15 kV to 400 kV) to reduce line losses.
- **Distribution:** they step the voltage down at substations and at street-level transformer stations (from 20 kV to 400/230 V).
- **Automation and robotics:** they supply robot cells, production lines, automated warehouses and data centres, providing isolation and disturbance filtering (see [section 4](#4-applications-in-automated-and-robotic-spaces)).
- **Industry and generation:** they supply motors and factories, connect wind and solar farms, and provide galvanic isolation between networks.
 
## 2. Construction
 
Physically, a three-phase transformer is usually a laminated three-leg core. Each leg carries a low-voltage (LV) winding next to the iron and a high-voltage (HV) winding outside it.
 
> **Figure 1.** Cutaway of a three-phase core-type transformer: HV windings and LV windings, terminals A, B, C and a, b, c.
>
> ![Figure 1](images/fig1-cutaway.png)
 
## 3. Winding connections
 
The three windings on each side can be connected in star (Y) or in delta (D). This gives four combinations, which differ in voltage ratio, phase shift and behaviour under unbalanced loads.
 
In the figures, the primary is shown in purple and the secondary in green. N₁/N₂ is the turns ratio per phase and V<sub>L</sub> is the line voltage.
 
> **Figure 2.** Diagrams of the four connections: Yy (0° shift, two neutrals), Dd (0° shift, no neutral), Yd (30° shift, Yd11) and Dy (30° shift, Dyn11).
>
> ![Figure 2](images/fig2-connections.png)
 
### 3.1 Star–star (Yy)
 
- Line-voltage ratio: V<sub>L1</sub>/V<sub>L2</sub> = N₁/N₂.
- Each winding withstands only V<sub>L</sub>/√3, so it needs less insulation and fewer turns. It is economical at high voltage and low current.
- It allows a neutral on both sides, so it suits four-wire distribution.
- It has two serious problems: with unbalanced loads the neutral point shifts, and there is no path for the third harmonics of the magnetising current, which distorts the voltages. For that reason it is little used, or a delta tertiary winding is added to stabilise it.
 
> **Figure 3.** Star–star connection, realistic drawing with jumpers and terminals.
>
> ![Star–star, realistic](images/yy-realistic.png)
 
> **Figure 4.** Star–star connection, electrical diagram with windings and polarity.
>
> ![Star–star, electrical](images/yy-electrical.png)
 
### 3.2 Delta–delta (Dd)
 
- Line-voltage ratio: V<sub>L1</sub>/V<sub>L2</sub> = N₁/N₂, with no phase shift.
- Third harmonics circulate inside the delta and do not propagate, and it tolerates unbalanced loads well.
- If one single-phase transformer in a bank fails, the other two can keep running in open delta (V-V) at 58 % of the power.
- It has no neutral on either side. Each winding withstands the full line voltage, so it needs more turns and more insulation.
- It is used in industry, at medium voltage and wherever continuity of service matters more than a neutral.
 
> **Figure 5.** Delta–delta connection, realistic drawing with jumpers and terminals.
>
> ![Delta–delta, realistic](images/dd-realistic.png)
 
> **Figure 6.** Delta–delta connection, electrical diagram with windings and polarity.
>
> ![Delta–delta, electrical](images/dd-electrical.png)
 
### 3.3 Star–delta (Yd)
 
- Line-voltage ratio: V<sub>L1</sub>/V<sub>L2</sub> = √3·N₁/N₂, with a 30° phase shift (Yd11).
- It has a neutral on the primary, which can be earthed.
- The secondary delta absorbs harmonics and balances the loads.
- It is typical for stepping the voltage down at transmission substations.
 
> **Figure 7.** Star–delta connection (Yd11), realistic drawing with jumpers and terminals.
>
> ![Star–delta, realistic](images/yd-realistic.png)
 
> **Figure 8.** Star–delta connection (Yd11), electrical diagram with windings and polarity.
>
> ![Star–delta, electrical](images/yd-electrical.png)
 
### 3.4 Delta–star (Dy)
 
- Line-voltage ratio: V<sub>L1</sub>/V<sub>L2</sub> = N₁/(√3·N₂), with a 30° phase shift (Dyn11).
- It provides an accessible neutral on the secondary, useful for supplying single-phase loads at 230 V and three-phase loads at 400 V.
- It is the most common configuration in distribution transformer stations (for example, 20 kV to 400/230 V).
- It is also used as a step-up transformer in generation, with the delta on the alternator side and the star with earthed neutral on the grid side.
 
> **Figure 9.** Delta–star connection (Dyn11), realistic drawing with jumpers and terminals.
>
> ![Delta–star, realistic](images/dy-realistic.png)
 
> **Figure 10.** Delta–star connection (Dyn11), electrical diagram with windings and polarity.
>
> ![Delta–star, electrical](images/dy-electrical.png)
 
## 4. Applications in automated and robotic spaces
 
In an automated plant the three-phase transformer does more than change the voltage: it also isolates, limits the short-circuit current and filters disturbances between the grid and the electronic equipment. These are its main functions.
 
### 4.1 Supplying robot cells
 
- Many industrial controllers and robots are supplied at 200–240 V or 480 V, voltages different from the 400 V of the European grid. A matching transformer, normally Dyn11 or Yd, bridges the difference.
- Galvanic isolation separates the cell from the grid and reduces the spread of disturbances and leakage currents.
- One transformer per cell, or per group of cells, confines the consequences of a fault to one area of the plant.
 
```mermaid
flowchart LR
    G["MV grid<br/>20 kV"] --> T1["T1 Dyn11<br/>20 kV / 400 V"]
    T1 --> P["Main panel<br/>400 V · TN-S"]
    P --> T2["T2 isolation<br/>400 V / 480 V"]
    T2 --> R["Robot controller<br/>480 V · 3~"]
    P --> C["PLC and sensors<br/>230 V L-N / 24 V DC"]
    R --> M["Robot and servos<br/>guarded cell"]
```
 
> **Figure 11.** Robot cell supplied through an isolation and voltage-matching transformer. One cell, one transformer: a fault does not affect the rest of the plant.
 
> **Figure 12.** Robot cell, realistic representation with the cabling between equipment.
>
> ![Robot cell, realistic](images/robot-cell-realistic.png)
 
### 4.2 Variable-frequency drives and servo drives
 
- Drives are non-linear loads that inject harmonics, mainly the 5th and 7th. An isolation transformer adds series impedance and smooths those currents.
- At high power, 12-pulse transformers are used, with one star secondary (Dy11) and one delta secondary (Dd0). Their 30° shift cancels the 5th and 7th harmonics on the grid side.
- The transformer impedance also limits the short-circuit current seen by the rectifiers and power semiconductors.
 
```mermaid
flowchart LR
    G["MV grid"] --> T["Transformer<br/>3-winding: primary + 2 secondaries"]
    T -->|"Sec. Y · 0°"| R1["Rectifier 1<br/>6 pulses"]
    T -->|"Sec. D · 30°"| R2["Rectifier 2<br/>6 pulses"]
    R1 --> DC["DC bus"]
    R2 --> DC
    DC --> I["Inverter PWM"] --> M(("M<br/>Motor"))
```
 
> **Figure 13.** 12-pulse drive with a transformer with two secondaries shifted by 30°. The 30° shift between the secondaries cancels the 5th and 7th harmonics on the grid, leaving the 11th and 13th.
 
> **Figure 14.** 12-pulse drive, realistic representation with the two secondaries and the shielded cable to the motor.
>
> ![12-pulse drive, realistic](images/12-pulse-realistic.png)
 
### 4.3 Automated warehouses, logistics and production lines
 
- Stacker cranes, conveyors, automated guided vehicles (AGVs) and charging stations are supplied from a main panel fed by a Dyn11 transformer in a TN-S system.
- The accessible neutral provides 230 V phase-to-neutral for 24 V supplies for PLCs, sensors and lighting, and 400 V three-phase for motors and drives.
- With many switch-mode supplies the neutral carries third harmonics. A delta primary is advisable and, at times, K-factor transformers or generous sizing.
 
```mermaid
flowchart TD
    T1["T1 Dyn11<br/>20 kV / 400 V"] --> P["Main panel<br/>L1 L2 L3 N PE"]
    P --> S["Stacker crane<br/>400 V · 3~"]
    P --> C["Conveyors<br/>400 V · 3~"]
    P --> A["AGV charger<br/>400 V · 3~"]
    P --> L["24 V supply<br/>PLC · 230 V L-N"]
```
 
> **Figure 15.** TN-S distribution of an automated warehouse from a Dyn11 transformer. The primary delta traps third harmonics; the neutral gives 230 V for control.
 
> **Figure 16.** Automated warehouse, realistic representation with the cable tray feeding each load.
>
> ![Automated warehouse, realistic](images/warehouse-realistic.png)
 
### 4.4 Continuity of service and safety
 
- A Dd 1:1 isolation transformer creates an IT system for processes that must not stop because of a first earth fault. An insulation monitor raises the alarm and allows repair with the line running.
- An electrostatic shield between windings reduces common-mode noise in clean rooms, laboratories, industrial operating theatres and data centres.
- A transformer dedicated to the automation machinery prevents switching of other loads in the building from disturbing the PLCs.
 
```mermaid
flowchart LR
    G["400 V grid<br/>Main panel"] --> T["Dd isolation<br/>1:1 ratio"]
    T --> L["Critical line (IT)<br/>no earthed neutral<br/>Robots, PLCs and drives"]
    L -.- IMD["Insulation monitor"]
```
 
> **Figure 17.** Critical line in an IT system with a Dd 1:1 isolation transformer and an insulation monitor. The first fault to frame does not trip the protection: the monitor alarms and repair is done with the line running.
 
> **Figure 18.** Critical line in an IT system, realistic representation with the insulation monitor panel.
>
> ![IT system, realistic](images/it-realistic.png)
 
### 4.5 Selection criteria
 
- **Inrush current:** when a transformer is energised, peaks of 5 to 12 times the rated current appear. Choose protection with a suitable curve (for example, type D) or use soft starting.
- **Harmonics:** with many electronic loads, size with a K-factor or a power margin, and check heating.
- **Vector group:** it must match that of the other transformers in the installation if they are to run in parallel.
- **Efficiency:** new distribution transformers in the EU must comply with the Ecodesign Regulation (EU) 548/2014, which sets no-load and load losses.
- **Environment:** the automation room usually calls for low noise, good ventilation and, indoors, a cast-resin dry-type transformer rather than an oil-filled one.
 
### Summary of applications and recommended connections
 
| Application | Usual connection | Reason |
|---|---|---|
| Main supply to the plant or building | Dyn11 | Neutral for 230 V control and 400 V power; the delta traps zero-sequence currents and third harmonics. |
| Robot cell with a 200–240 V or 480 V controller | Dyn11 or Yd, isolation type | Matches the grid voltage to the controller and galvanically isolates the cell. |
| High-power drives and servo drives | Dy11 with Dd0 (12-pulse) | Two secondaries shifted by 30° cancel the 5th and 7th harmonics on the primary. |
| Critical line that must not stop on a first fault | Dd, 1:1 isolation (IT system) | With no earthed neutral, a first earth fault does not trip the protection and can be flagged by an insulation monitor. |
| Automated warehouse, stacker cranes and conveyors | Dyn11 | Four-wire distribution with selective protection and TN-S earthing. |
| Clean room, laboratory or data centre | Dyn11 with electrostatic shield | Reduces the common-mode noise that reaches PLCs, sensors and electronic equipment. |
 
## 5. Comparative summary
 
| Connection | Line-voltage ratio | Phase shift | Neutral | Typical application | Advantage or drawback |
|---|---|---|---|---|---|
| Yy | V<sub>L1</sub>/V<sub>L2</sub> = N₁/N₂ | 0° (Yy0) | Yes, on both sides | Grids with a tertiary winding; rarely used | Less insulation; sensitive to unbalance and harmonics |
| Dd | V<sub>L1</sub>/V<sub>L2</sub> = N₁/N₂ | 0° (Dd0) | No | Industry and medium voltage | Open delta at 58 %; more insulation |
| Yd | V<sub>L1</sub>/V<sub>L2</sub> = √3·N₁/N₂ | 30° (Yd11) | On the primary | Step-down at transmission substations | The delta absorbs harmonics |
| Dy | V<sub>L1</sub>/V<sub>L2</sub> = N₁/(√3·N₂) | 30° (Dyn11) | On the secondary | Distribution (20 kV to 400/230 V); generator step-up | Neutral for single-phase and three-phase loads |
 
## 6. Vector group and parallel operation
 
The 30° shift between primary and secondary, hour index 11 in IEC nomenclature, matters when connecting transformers in parallel. They can only be paralleled if they have the same vector group, the same transformation ratio and a similar short-circuit voltage.
