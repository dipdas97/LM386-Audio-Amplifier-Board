# LM386 Audio Amplifier Board

Audio amplifier PCB designed in KiCad around the **LM386** (`U1`) low-voltage audio power amplifier IC.

## Board & Circuit Overview
- **Amplifier IC:** `LM386` (`U1`)
- **Inputs & Controls:** Audio input/signal connection (`J1`), adjustment/gain stage (`RV1`), and through-hole resistors (`R1`, `R2`)
- **Power & Output:** Power connector (`J2`), switch header (`SW1`), speaker/output header (`LS1`), and bulk electrolytic capacitors (`C1`, `C3`, `C4`)

## Repository Files
- `Step1C.kicad_pro`, `Step1C.kicad_sch`, `Step1C.kicad_pcb` — KiCad project, schematic, and PCB layout files
- `Step1C-*.gbr` — Gerber fabrication files (`F_Cu`, `B_Cu`, `F_Mask`, `B_Mask`, `F_Silkscreen`, `B_Silkscreen`, `Edge_Cuts`)
- `Step1C-*.drl` & `Step1C-job.gbrjob` — Drill and Gerber job files
- `LM386.png` — 3D PCB preview image

## Status
- Schematic, 2-layer PCB layout, 3D preview, and Gerber/drill files generated in KiCad.
