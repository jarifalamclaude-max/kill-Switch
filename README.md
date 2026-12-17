# Magnetic Kill Switch: 4S LiPo, XT60

This is a magnetic kill switch for BRACU Duburi's underwater robot. The board sits inside the hull and a magnet plug sits outside. With the plug in, the ESCs get power. Pull the plug out and the power is cut about 1.5 ms later.

| | |
|---|---|
| Battery | **4S LiPo only** (16.8 V max) |
| Connectors | XT60 in (battery), XT60 out (ESCs): 30 A continuous, 60 A burst |
| Switch | 3 × IRFB7430 (TO-220, 40 V, 1.3 mΩ) in parallel, **high side**: GND passes straight through |
| Board | 86 × 89 mm, 2 layers, **2 oz copper**, all parts through-hole |

**This board has not been built or tested yet.** Every number below comes from KiCad DRC (0 violations, 0 unconnected) and ngspice simulations of the PCB's netlist.

**Do not use it on 5S or 6S.** The MOSFETs are 40 V parts and the TVS diodes are 22 V parts.

![Board, top](docs/board_top.png)

Schematic: [`docs/schematic.png`](docs/schematic.png) ([SVG](docs/schematic.svg))

## Files

| | |
|---|---|
| `kicad/kill_switch.kicad_pro` | KiCad project. Opens in KiCad 7, 8, 9 or 10. The 3D models are in `kicad/3dmodels/`, so keep the folder together |
| `kill_switch_gerber_jlcpcb.zip` | Gerbers and drill files to order the PCB |
| `BOM.csv` | Every part with its quantity, plus the wire, the fuse and the screws |
| `docs/` | Board pictures (top and bottom) and the schematic |
| `mech/` | Dock, plug, T-handle and the inside sensor bracket (OpenSCAD source and STL files) |

## How it works

1. **Two sensors in series.** A Hall module (KY-003, A3144) and a reed door contact (MC-38) must both see the magnet. If any one sensor fails (a Hall stuck on, a welded reed, a cut cable, a Hall without power), the board still kills.
2. **Arm delay and debounce.** The switch turns on about 0.8 s after the plug goes in. A sensor gap shorter than about 1 ms (vibration) is ignored. A real pull kills in about 1.5 ms.
3. **Pre-charge first.** An IRF9540N charges the ESC capacitors through a 0.5 A PTC and 2 × 22 Ω, at about 1.4 A. This avoids a big inrush current into empty capacitors.
4. **One LM339 does the sequencing.** The main MOSFETs turn on only when VOUT is above half of VIN. If the ESC side is shorted, the pre-charge stops and the board stays off until the magnet is pulled. A short while the board is running also trips it.
5. **Gate drive.** An isolated 5 V → 12 V module (B0512S) floats on the MOSFET sources, so the gates get about 13 V. A PC817 switches it on. A BC327 pulls the gates down fast.
6. **Clamps.** 1.5KE22A TVS diodes sit on the battery and ESC sides. A P6KE18A clamps gate to source, and a 15 V zener protects the gate supply.
7. **LEDs.** Blue HALL and blue REED light when each sensor sees the magnet. Red LIVE means the ESCs are powered.

Not included: under- and over-voltage lockout, a second kill path, an over-current trip below a hard short, and a status line to the Jetson.

## Simulated numbers (4S)

| | |
|---|---|
| Turn-on after the plug goes in | 0.82 s |
| Kill after the plug leaves | 1.5 ms (also with any one sensor faulty) |
| MOSFET drop, 3 in parallel | 16 mV at 30 A, 32 mV at 60 A |
| Short on the ESC side while live | Off in 0.42 ms. Highest MOSFET V<sub>DS</sub> is 29 V (rated 40 V), gate peak 15.8 V |
| Plug in with the ESC side shorted | Never turns on |
| Heat at 60 A, with the 12 AWG wires | Busiest MOSFET carries 22 A, about 1.3 W when hot. At 30 A each MOSFET dissipates about 0.3 W |

## Buying

`BOM.csv` has the full list. The main parts:

- 3 × IRFB7430PbF, 1 × IRF9540NPbF
- AMASS XT60PW-M (battery side) and XT60PW-F (ESC side), right-angle PCB mount
- Mornsun B0512S-1WR3. Check its pins against the board: 1 GND, 2 Vin, 3 0 V, 4 +Vo
- LM339N, PC817, L7805CV
- 2 × 1.5KE22A, P6KE18A, 1N4744A, 1N4007, 2 × 1N4148, BZX55C12
- Littelfuse RXEF050 PTC, 2 × 22 Ω 2 W
- About 0.2 m of 12 AWG bare copper wire, and a 60 A fuse (ANL / MIDI) for the battery + lead
- KY-003 Hall module. Check its pin order (S, +, −) with a multimeter, because some clones swap + and −
- MC-38 wired door contact. It must close when the magnet is near, so check it with a multimeter
- N52 magnet, 15 mm diameter × 10 mm, axially magnetised

**Ordering the PCB (JLCPCB):** upload `kill_switch_gerber_jlcpcb.zip`. Choose 2 layers, 1.6 mm, **2 oz copper**, HASL.

## Building and wiring

- Solder **12 AWG bare copper wire** along the bare VIN and VOUT strips on top. Bend a C-shaped piece along the bare GND strip on the bottom, from the J2 minus pin to the J1 minus pin.
- D1 and D2 (1.5KE22A) are unidirectional. The band (cathode) goes to the side marked "K".
- Wire it as: battery → 60 A fuse → J1 (XT60, battery). The ESC harness goes to J2 (XT60). Use 12 AWG silicone cable, as short as possible.
- J3 → KY-003 (1 = S, 2 = +, 3 = −). J4 → MC-38 (two wires, either way round).
- Run the battery + and − as a twisted pair, at least 10 cm from the sensors.
- There is no reverse-polarity protection, so keep the XT60 keyed.
- The tabs of the 3 MOSFETs are all VIN. A copper or aluminium bar can be bolted across them (M3, no insulators) for extra cooling.

## Mechanics

- The dock is glued to the outside of the hull, so there are no holes through the hull. The hull wall must be non-magnetic: acrylic, polycarbonate or aluminium, never steel.
- The plug carries the magnet with its **south pole toward the hull**, because the A3144 only reacts to a south pole on its printed face. If the HALL LED stays off with the plug in, flip the magnet.
- An O-ring on the plug snaps into a groove in the dock. Pulling it out takes 10–20 N.
- Inside the hull, the printed bracket holds the A3144 flat against the wall on the plug's axis, with the MC-38 12 mm off the axis.
- Keep steel away from the sensors. Park the pulled plug at least 12 cm away.

## Pre-dive check

1. Plug out, battery in: all three LEDs are off.
2. Push the plug in: both blue LEDs come on, then about 1 s later the red LIVE LED. If only one blue LED lights, do not dive.
3. Pull the plug: LIVE goes off at once and the thrusters stop.

## First test

Test on a bench supply with a current limit first. Then test with the battery and one ESC, then at full current. After a long full-throttle run, feel the MOSFETs, the wires and the XT60s.

## Bangla-English summary

- Shudhu 4S LiPo (16.8 V max). 5S/6S-e chalaben na, karon MOSFET 40 V ar TVS 22 V.
- Battery ar ESC dui dikei XT60 (30 A continuous, 60 A burst). Board 86 × 89 mm, shob part through-hole.
- 3 ta IRFB7430 high side switch hishebe. GND shoja chole jay.
- Hall (KY-003) ar reed (MC-38) dutoi magnet dekhle tobei chalu hoy. Magnet tanle ~1.5 ms-e power off hoy. Chalu obosthay short hole 0.4 ms-e off hoy. Short thakle chalu-i hoy na.
- Bare strip-e 12 AWG khali tamar tar solder korte hobe. Battery + tare 60 A fuse rakhben.
- Board ekhono banano ba test kora hoyni. Prothome bench supply-te current limit diye test korben.
