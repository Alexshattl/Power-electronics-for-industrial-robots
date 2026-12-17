**Three-phase transformers** Uses, connections and operation 

# **1. What they are and what they are used for** 

A three-phase transformer transfers energy between two three-phase networks at different voltages without changing the frequency. It is used in four main areas: 

- **Transmission:** they step the voltage up at the power station output (for example, from 15 kV to 400 kV) to reduce line losses. 

- **Distribution:** they step the voltage down at substations and at street-level transformer stations (from 20 kV to 400/230 V). 

- **Automation and robotics:** they supply robot cells, production lines, automated warehouses and data centres, providing isolation and disturbance filtering (see section 4). 

- **Industry and generation:** they supply motors and factories, connect wind and solar farms, and provide galvanic isolation between networks. 

# **2. Construction** 

Physically, a three-phase transformer is usually a laminated three-leg core. Each leg carries a low-voltage (LV) winding next to the iron and a high-voltage (HV) winding outside it. Figure 1 shows a realistic cutaway. 



<!-- Start of picture text -->
A B<br>HV terminals<br>Laminated core<br>HV winding<br>m m LV winding<br>LV terminals<br>b<br><!-- End of picture text -->

_Figure 1. Cutaway of a three-phase core-type transformer: HV windings (blue) and LV windings (copper), terminals A, B, C and a, b, c._ 

Three-phase transformers · Page 1 

# **3. Winding connections** 

The three windings on each side can be connected in star (Y) or in delta (D). This gives four combinations, which differ in voltage ratio, phase shift and behaviour under unbalanced loads. In figure 2, the primary is shown in purple and the secondary in green. N₁/N is the₂ turns ratio per phase and VL is the line voltage. 



<!-- Start of picture text -->
Star-star (Yy) Delta-delta (Dd)<br>0° shift, two neutrals 0° shift, no neutral<br>A A a<br>B b<br>B b C<br>Primary Secondary Primary Secondary<br>Star-delta (Yd) Delta-star (Dy)<br>30° shift (Yd11) 30° shift (Dyn11)<br>A a A<br>B<br>C B<br>Primary Secondary Primary Secondary<br><!-- End of picture text -->

_Figure 2. Diagrams of the four connections: Yy, Dd, Yd and Dy._ 

## **3.1 Star–star (Yy)** 

- Line-voltage ratio: VL1/VL2 = N₁/N₂. 

- Each winding withstands only VL/√3, so it needs less insulation and fewer turns. It is economical at high voltage and low current. 

- It allows a neutral on both sides, so it suits four-wire distribution. 

- It has two serious problems: with unbalanced loads the neutral point shifts, and there is no path for the third harmonics of the magnetising current, which distorts the voltages. For that reason it is little used, or a delta tertiary winding is added to stabilise it. 

Three-phase transformers · Page 2 



<!-- Start of picture text -->
A B N C<br>O<br>Primary (HV)<br>A1 A2 B1 B2 C1 C2<br>Core<br>HV winding<br>LV winding<br>a1 a2 b1 b2 c1<br>Secondary (LV) Jumpers<br>Line<br>a b n C<br><!-- End of picture text -->

_Figure: Star–star connection, realistic drawing with jumpers and terminals._ 



<!-- Start of picture text -->
Primary·star Secondary·star<br>Core<br>A O a<br>A1 A2 a2 a1<br>Bo b<br>B1 B2 b2 b1<br>CO<br>C1 C2 c2 c1<br>N n<br>●Terminal 1 of each winding (same instantaneous polarity)<br><!-- End of picture text -->

_Figure: Star–star connection, electrical diagram with windings and polarity._ 

## **3.2 Delta–delta (Dd)** 

- Line-voltage ratio: VL1/VL2 = N₁/N₂, with no phase shift. 

- Third harmonics circulate inside the delta and do not propagate, and it tolerates unbalanced loads well. 

- If one single-phase transformer in a bank fails, the other two can keep running in open delta (V-V) at 58 % of the power. 

- It has no neutral on either side. Each winding withstands the full line voltage, so it needs more turns and more insulation. 

- It is used in industry, at medium voltage and wherever continuity of service matters more than a neutral. 

Three-phase transformers · Page 3 



<!-- Start of picture text -->
A B<br>Primary (HV)<br>A1 A2 B1 B2 C1 C2<br>Core<br>HV winding<br>LV winding<br>a1 a2 b1 b2 c1<br>Secondary (LV) Jumpers<br>Line<br>a b C<br><!-- End of picture text -->

_Figure: Delta–delta connection, realistic drawing with jumpers and terminals._ 



<!-- Start of picture text -->
Primary·delta Secondary·delta<br>Core<br>A O a<br>A1 A2 a2 a1<br>B b<br>B1 B2 b2 b1<br>C1 C2 c2 c1<br><!-- End of picture text -->

●Terminal 1 of each winding (same instantaneous polarity) 

_Figure: Delta–delta connection, electrical diagram with windings and polarity._ 

## **3.3 Star–delta (Yd)** 

- Line-voltage ratio: VL1/VL2 = √3·N₁/N₂, with a 30° phase shift (Yd11). 

- It has a neutral on the primary, which can be earthed. 

- The secondary delta absorbs harmonics and balances the loads. 

- It is typical for stepping the voltage down at transmission substations. 

Three-phase transformers · Page 4 



<!-- Start of picture text -->
A B N C<br>O<br>Primary (HV)<br>A1 A2 B1 B2 C1 C2<br>Core<br>HV winding<br>LV winding<br>a1 a2 b1 b2 c1<br>Secondary (LV) Jumpers<br>Line<br>a b C<br><!-- End of picture text -->

_Figure: Star–delta connection (Yd11), realistic drawing with jumpers and terminals._ 



<!-- Start of picture text -->
Primary·star Secondary·delta<br>Core<br>A O a<br>A1 A2 a2 a1<br>B b<br>B1 B2 b2 b1<br>C<br>C1 C2 c2 c1<br>N<br>●Terminal 1 of each winding (same instantaneous polarity)<br><!-- End of picture text -->

_Figure: Star–delta connection (Yd11), electrical diagram with windings and polarity._ 

## **3.4 Delta–star (Dy)** 

- Line-voltage ratio: VL1/VL2 = N₁/(√3·N₂), with a 30° phase shift (Dyn11). 

- It provides an accessible neutral on the secondary, useful for supplying single-phase loads at 230 V and three-phase loads at 400 V. 

- It is the most common configuration in distribution transformer stations (for example, 20 kV to 400/230 V). 

- It is also used as a step-up transformer in generation, with the delta on the alternator side and the star with earthed neutral on the grid side. 

Three-phase transformers · Page 5 



<!-- Start of picture text -->
A B C<br>Primary (HV)<br>A1 A2 B1 B2 C1 C2<br>Core<br>HV winding<br>LV winding<br>a1 a2 b1 b2 c1<br>Secondary (LV) Jumpers<br>Line<br>a b n C<br><!-- End of picture text -->

_Figure: Delta–star connection (Dyn11), realistic drawing with jumpers and terminals._ 



<!-- Start of picture text -->
Primary·delta Secondary·star<br>Core<br>A O a<br>A1 A2 a2 a1<br>B b<br>B1 B2 b2 b1<br>C1 C2 c2 c1<br>n<br>●Terminal 1 of each winding (same instantaneous polarity)<br><!-- End of picture text -->

_Figure: Delta–star connection (Dyn11), electrical diagram with windings and polarity._ 

# **4. Applications in automated and robotic spaces** 

In an automated plant the three-phase transformer does more than change the voltage: it also isolates, limits the short-circuit current and filters disturbances between the grid and the electronic equipment. These are its main functions. 

## **4.1 Supplying robot cells** 

- Many industrial controllers and robots are supplied at 200–240 V or 480 V, voltages different from the 400 V of the European grid. A matching transformer, normally Dyn11 or Yd, bridges the difference. 

Three-phase transformers · Page 6 

- Galvanic isolation separates the cell from the grid and reduces the spread of disturbances and leakage currents. 

- One transformer per cell, or per group of cells, confines the consequences of a fault to one area of the plant. 



<!-- Start of picture text -->
T1 Dyn11 T2 isolation<br>20 kV / 400 V 400 V / 480 V<br>MV grid Main panel Robot controller<br>20 kV 400 V· TN-S 480 V· 3~<br>Isolates and matches voltage<br>Neutral to earth<br>PLC and sensors Robot and servos<br>230 V L-N/24 V DC Guarded cell<br><!-- End of picture text -->

One cell, one transformer: a fault does not affect the rest of the plant 

_Figure: robot cell supplied through an isolation and voltage-matching transformer._ 



<!-- Start of picture text -->
PLC 24 V<br>20 kV<br>24V<br>MV CELL PANEL 400 V<br>CTRL<br>400 V 480 V<br>MV cell T1 Dyn11 Main panel T2 isolation Controller Robot<br>20 kV 20 kV / 400 V TN-S 400 V / 480 V<br>MV cable Power _ 24 V control<br><!-- End of picture text -->

_Figure: robot cell, realistic representation with the cabling between equipment._ 

## **4.2 Variable-frequency drives and servo drives** 

- Drives are non-linear loads that inject harmonics, mainly the 5th and 7th. An isolation transformer adds series impedance and smooths those currents. 

- At high power, 12-pulse transformers are used, with one star secondary (Dy11) and one delta secondary (Dd0). Their 30° shift cancels the 5th and 7th harmonics on the grid side. 

- The transformer impedance also limits the short-circuit current seen by the rectifiers and power semiconductors. 

Three-phase transformers · Page 7 



<!-- Start of picture text -->
Sec. Y · 0°<br>Rectifier 1<br>6 pulsos<br>Transformer<br>Inverter<br>MV grid 3-winding PWM M<br>Primary + 2 sec. Rectifier 2 Motor<br>Sec. D · 30° 6 pulsos<br>DC bus<br>The 30° shift between the secondaries cancels the 5th and 7th harmonics on the grid,<br>leaving the 11th and 13th.<br><!-- End of picture text -->

_Figure: 12-pulse drive with a transformer with two secondaries shifted by 30°._ 



<!-- Start of picture text -->
20 kV<br>12-PULSE DRIVE<br>MV CELL<br>Sec. Y · 0°<br>shielded cable<br>Sec. D · 30°<br>MV cell Transformer Drive Motor Load<br>20 kV primary + 2 secondaries 12-pulse<br>MV cable Secondary Y Secondary D Motor<br><!-- End of picture text -->

_Figure: 12-pulse drive, realistic representation with the two secondaries and the shielded cable to the motor._ 

## **4.3 Automated warehouses, logistics and production lines** 

- Stacker cranes, conveyors, automated guided vehicles (AGVs) and charging stations are supplied from a main panel fed by a Dyn11 transformer in a TN-S system. 

- • The accessible neutral provides 230 V phase-to-neutral for 24 V supplies for PLCs, sensors and lighting, and 400 V three-phase for motors and drives. 

- With many switch-mode supplies the neutral carries third harmonics. A delta primary is advisable and, at times, K-factor transformers or generous sizing. 

Three-phase transformers · Page 8 



<!-- Start of picture text -->
T1 Dyn11<br>20 kV / 400 V<br>Main panel · L1 L2 L3 N PE<br>M id<br>Neutral to earth Stacker crane Conveyors AGV charger 24 V supply<br>400 V· 3~ 400V·3~ 400 V· 3~ PLC· 230 V L-N<br>The primary delta traps third harmonics; the neutral gives 230 V for control<br><!-- End of picture text -->

_Figure: TN-S distribution of an automated warehouse from a Dyn11 transformer._ 



<!-- Start of picture text -->
400 V · L1 L2 L3 N PE<br>PLC 24 V<br>20 kV<br>24 V<br>PANEL<br>MT<br>400 V<br>MV cell T1 Dyn11 Main panel Stacker crane Conveyors AGV charger<br>20 kV / 400 V TN-S<br>MV cable Power (cable tray) 24 V control<br><!-- End of picture text -->

_Figure: automated warehouse, realistic representation with the cable tray feeding each load._ 

## **4.4 Continuity of service and safety** 

- A Dd 1:1 isolation transformer creates an IT system for processes that must not stop because of a first earth fault. An insulation monitor raises the alarm and allows repair with the line running. 

- An electrostatic shield between windings reduces common-mode noise in clean rooms, laboratories, industrial operating theatres and data centres. 

- A transformer dedicated to the automation machinery prevents switching of other loads in the building from disturbing the PLCs. 

Three-phase transformers · Page 9 



<!-- Start of picture text -->
Dd isolation<br>1:1 ratio<br>400 V grid No earthed neutral (IT) Critical line<br>Main panel Robots, PLCs and drives<br>First fault<br>to frame<br>Monitor<br>isolation<br>The first fault does not trip the protection: the monitor alarms and repair is done with the line running<br><!-- End of picture text -->

_Figure: critical line in an IT system with a Dd 1:1 isolation transformer and an insulation monitor._ 



<!-- Start of picture text -->
PANEL IT PANEL<br>400 V<br>IMD<br>400 V critical line CTRL<br>PE<br>Main panel Dd isolation IT panel Controller Robot<br>1:1 ratio insulation monitor<br>Power cable IT line (no earthed neutral)<br><!-- End of picture text -->

_Figure: critical line in an IT system, realistic representation with the insulation monitor panel._ 

## **4.5 Selection criteria** 

- Inrush current: when a transformer is energised, peaks of 5 to 12 times the rated current appear. Choose protection with a suitable curve (for example, type D) or use soft starting. 

- Harmonics: with many electronic loads, size with a K-factor or a power margin, and check heating. 

- Vector group: it must match that of the other transformers in the installation if they are to run in parallel. 

- Efficiency: new distribution transformers in the EU must comply with the Ecodesign Regulation (EU) 548/2014, which sets no-load and load losses. 

- Environment: the automation room usually calls for low noise, good ventilation and, indoors, a cast-resin dry-type transformer rather than an oil-filled one. 

### **Summary of applications and recommended connections** 

|**Application**|**Usual connection**|**Reason**|
|---|---|---|
|Main supply to the plant|Dyn11|Neutral for 230 V control and 400 V power; the delta|
|or building||traps zero-sequence currents and third harmonics.|



Three-phase transformers · Page 10 

|**Application**|**Usual connection**|**Reason**|
|---|---|---|
|Robot cell with a 200–<br>240 V or 480 V<br>controller|Dyn11 or Yd,<br>isolation type|Matches the grid voltage to the controller and<br>galvanically isolates the cell.|
|High-power drives and<br>servo drives|Dy11 with Dd0 (12-<br>pulse)|Two secondaries shifted by 30° cancel the 5th and 7th<br>harmonics on the primary.|
|Critical line that must not<br>stop on a first fault|Dd, 1:1 isolation (IT<br>system)|With no earthed neutral, a first earth fault does not trip<br>the protection and can be flagged by an insulation<br>monitor.|
|Automated warehouse,<br>stacker cranes and<br>conveyors|Dyn11|Four-wire distribution with selective protection and TN-<br>S earthing.|
|Clean room, laboratory<br>or data centre|Dyn11 with<br>electrostatic shield|Reduces the common-mode noise that reaches PLCs,<br>sensors and electronic equipment.|



# **5. Comparative summary** 

|**Connection**|**Line-voltage ratio**|**Phase**<br>**shift**|**Neutral**|**Typical**<br>**application**|**Advantage or**<br>**drawback**|
|---|---|---|---|---|---|
|Yy|VL1/VL2 = N /N<br>₁<br>₂|0° (Yy0)|Yes, on<br>both sides|Grids with a tertiary<br>winding; rarely used|Less insulation;<br>sensitive to<br>unbalance and<br>harmonics|
|Dd|VL1/VL2 = N /N<br>₁<br>₂|0° (Dd0)|No|Industry and<br>medium voltage|Open delta at 58<br>%; more<br>insulation|
|Yd|VL1/VL2 = √3·N /N<br>₁<br>₂|30°<br>(Yd11)|On the<br>primary|Step-down at<br>transmission<br>substations|The delta<br>absorbs<br>harmonics|
|Dy|VL1/VL2 =<br>N /(√3·N )<br>₁<br>₂|30°<br>(Dyn11)|On the<br>secondary|Distribution (20 kV<br>to 400/230 V);<br>generator step-up|Neutral for<br>single-phase<br>and three-phase<br>loads|



# **6. Vector group and parallel operation** 

The 30° shift between primary and secondary, hour index 11 in IEC nomenclature, matters when connecting transformers in parallel. They can only be paralleled if they have the same vector group, the same transformation ratio and a similar short-circuit voltage. 

Three-phase transformers · Page 11 

