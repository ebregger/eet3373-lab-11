# EET3373 Lab 10 & Lab 11 — Program Control Instructions (RSLogix 5000 v20.05)

PLC ladder logic projects for **Amatrol EET3373 Lab 10 & Lab 11** (*Program Control Instructions*) targeting the **Amatrol 990-PAB53** trainer (**CompactLogix `1769-L23E-QBFC1B`**, Rev `20.11`, **RSLogix 5000 v20.05**).

## Quick Start — Open the `.ACD` Files
Download or clone this repository and **open the compiled `.ACD` project files directly in RSLogix 5000 v20.05** (`File → Open`), then download to the 990-PAB53 trainer:

- **`L8S5ERB.ACD`** — Skill 5: Conveyor Motor with Alarm & Reset Subroutines (`JSR`)
- **`L8S6ERB.ACD`** — Skill 6: `JMP` and `LBL` Program Control
- **`Program_Demo.ACD`** — Lab 10 / Lab 11 Capstone Demo: Automated Batch Packaging Line (`MCR` + Subroutines + `JMP`/`LBL`)

*(Matching `.L5X` XML exports are also included in the repo as readable source/backup copies if you ever need to re-import into a different project.)*

## Repository Contents

| Assignment | Compiled Project (`.ACD`) | XML Exports (`.L5X`) | Notes |
| --- | --- | --- | --- |
| **Skill 5 (`L8S5ERB`)** | `L8S5ERB.ACD` | `L8S5ERB.L5X`, `L8S5ERB_MainProgram.L5X` | `JSR` to `Alarm` & `Alarm_Reset` subroutines; frozen subroutine outputs |
| **Skill 6 (`L8S6ERB`)** | `L8S6ERB.ACD` | `L8S6ERB.L5X`, `L8S6ERB_MainProgram.L5X` | 5-rung `JMP(JUMP_0)` / `LBL(JUMP_0)` with Controller-scoped `Internal_Coil_0` |
| **Capstone (`Program_Demo`)** | `Program_Demo.ACD` | `L10CapERB.L5X`, `L10CapERB_MainProgram.L5X` | Combines `MCR` Safety Zone, `JMP`/`LBL` Maintenance Bypass, and 3 `JSR` Subroutines |
| **Capstone Report** | — | `L10CapERB_Report.md` | Full case scenario, annotated ladder logic diagram, and step-by-step demo script |

---

## Program Demo Explanation (`Program_Demo.ACD`)

`Program_Demo.ACD` implements an **Automated Multi-Stage Batch Packaging Conveyor Line** that fills and indexes containers in **batches of 3** while demonstrating the distinct behavior of **`MCR`**, **Subroutines (`JSR`)**, and **`JMP`/`LBL`** on the 990-PAB53 trainer:

### Physical I/O Mapping (990-PAB53)
| Device | Address | Type | Function |
| --- | --- | --- | --- |
| `PB1` | `Local:1:I.Data.0` | NO Pushbutton | **Auto (`SS1=0`):** Start Batch Cycle<br>**Maint (`SS1=1`):** Reset Fault / Batch Complete, or Manual Motor Jog (once clear) |
| `PB2` | `Local:1:I.Data.1` | NC Pushbutton (`1`=OK, `0`=Pressed) | Master Safety E-Stop (drops the `MCR` Safety Zone) |
| `SS1` | `Local:1:I.Data.4` | NO Selector Switch | Mode Selector: Left (`0`) = Auto Batch, Right (`1`) = Maintenance Bypass (`JMP`) |
| `SS2` | `Local:1:I.Data.5` | NO Selector Switch | Overload / Conveyor Jam Sensor (`PS1`): Right (`1`) triggers `Fault_Alarm` |
| `DO0` | `Local:2:O.Data.0` | Output | Alarm Bell (steady ON while fault is latched) |
| `DO1` | `Local:2:O.Data.1` | Output | Beacon: **1 Hz flashing** on fault, **steady ON** when 3-unit batch finishes |
| `DO2` | `Local:2:O.Data.2` | Output | Hopper Filler Solenoid (ON for 3.0 s per container; inside `MCR` zone) |
| `MOTOR` (`F`) | `Local:2:O.Data.7` | Output | Conveyor Motor Forward (ON for 2.0 s per container or Maint Jog; inside `MCR` zone) |

### How the Three Program Control Instructions Work Together
1. **`MCR` Safety Zone (`MainRoutine` Rungs 11–15):**
   - Guards the physical motion/dispensing outputs (**Hopper `DO2`** and **Conveyor `MOTOR F`**) plus the retentive **`Batch_Counter` (`CTU`, `PRE = 3`)**.
   - Pressing **E-Stop (`PB2`)** or triggering an **Overload (`SS2`)** drops `MCR_Permissive`, forcing non-retentive outputs (`DO2`, `MOTOR`) OFF immediately while **`Batch_Counter.ACC` retains its count** across an E-Stop so production can resume without losing count.
   - Alarm indicators (`DO0`, `DO1`) remain outside the `MCR` zone so operators keep full fault and batch-complete visibility during shutdown.
2. **`JMP` / `LBL` Maintenance Bypass (`MainRoutine` Rungs 5–8):**
   - Turning `SS1` Right (`1`) executes `JMP(MAINT_BYPASS)`, completely skipping Auto Start and the `Auto_Batch` subroutine call and jumping to `LBL(MAINT_BYPASS)` for **Manual Motor Jog** (`PB1`) and **Service Reset**.
   - Kept strictly outside the `MCR` zone per Rockwell Automation best practices.
3. **Three Modular Subroutines (`JSR`):**
   - **`Auto_Batch`:** Two-stage container cycle — 3.0 s Hopper Fill (`Fill_Timer`) followed by 2.0 s Conveyor Index (`Index_Timer`), pulsing `Batch_Counter` after each unit until `ACC = 3` (then halts automatically and lights `DO1` steady ON).
   - **`Fault_Alarm`:** Latches `Fault_Latched` when `SS2` closes and runs a dual-timer **1 Hz (0.5 s ON / 0.5 s OFF) flashing beacon** (`Flash_Off_Tmr` / `Flash_On_Tmr`) alongside the steady Bell (`DO0`).
   - **`System_Reset`:** Runs only in Maintenance Mode (`SS1 = 1`) with overload cleared (`SS2 = 0`) when pressing `PB1` during a fault or completed batch. Clears `Fault_Latched`, resets `Batch_Counter` and all timers, and sets `Reset_Block` so the motor cannot jog until `PB1` is released.

See [`L10CapERB_Report.md`](L10CapERB_Report.md) for the complete annotated ladder logic diagrams and live demonstration script.

---

## Amatrol Self Review Answers (`M11136-AA08UEN-E2`)

### Segment 3: Self Review (Subroutines / `JSR`)
1. A subroutine is a program that can be called by another **routine**.
2. The JSR instruction is a program control instruction that causes the processor to run a(n) **subroutine**.
3. The JSR instruction's **Routine Name** field identifies the name of the subroutine.
4. When a JSR instruction is false, all outputs in the subroutine remain in their **last** states.
5. A subroutine saves **memory** because it is stored only once, although it can be called many times during a scan.

### Segment 4: Self Review (`JMP` / `LBL`)
1. The JMP instruction is a program control instruction which, when true, causes the PLC processor to **jump over** rungs of ladder logic.
2. A JMP instruction must always be used with a(n) **LBL** instruction.
3. The advantage of the JMP instruction is that it reduces processor **scan** time.
4. The LBL instruction must always be the **first** instruction on the rung.
5. When the **JMP** instruction is true, all program logic between it and the LBL instruction is frozen in its last state.
