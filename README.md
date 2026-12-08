# EET3373 Lab 10 — Program Control Instructions (RSLogix 5000 v20.05)

PLC ladder logic projects for **Amatrol EET3373 Lab 10** (*Program Control Instructions*) targeting the **Amatrol 990-PAB53** trainer (**CompactLogix `1769-L23E-QBFC1B`**, Rev `20.11`, **RSLogix 5000 v20.05**).

## Contents

| Assignment | Compiled Project (`.ACD`) | Standalone Controller L5X (`File → Open`) | Program Import L5X (`MainTask → Import Program`) | Notes |
| --- | --- | --- | --- | --- |
| **Skill 5 (`L8S5ERB`)** — Conveyor Motor with Alarm & Reset Subroutines | `L8S5ERB.ACD` | `L8S5ERB.L5X` | `L8S5ERB_MainProgram.L5X` | Uses `JSR` to `Alarm` & `Alarm_Reset` subroutines; frozen subroutine outputs |
| **Skill 6 (`L8S6ERB`)** — `JMP` and `LBL` Program Control | `L8S6ERB.ACD` | `L8S6ERB.L5X` | `L8S6ERB_MainProgram.L5X` | 5-rung `JMP(JUMP_0)` / `LBL(JUMP_0)` with Controller-scoped `Internal_Coil_0` |
| **Capstone (`L10CapERB` / `Program_Demo`)** — Automated Batch Packaging Line | `Program_Demo.ACD` | `L10CapERB.L5X` | `L10CapERB_MainProgram.L5X` | Combines `MCR` Safety Zone, `JMP`/`LBL` Maintenance Bypass, and 3 `JSR` Subroutines (`Auto_Batch`, `Fault_Alarm`, `System_Reset`) |
| **Capstone Report** | — | — | `L10CapERB_Report.md` | Case scenario description, annotated ladder logic diagrams, and live trainer demo script |

## Hardware & Style Conventions
- **Controller:** `1769-L23E-QBFC1B` (`MajorRev="20"`, `MinorRev="11"`, `SoftwareRevision="20.05"`).
- **Direct Physical I/O:** Uses `Local:1:I.Data.*` (`PB1` NO = `.0`, `PB2` NC = `.1`, `SS1` NO = `.4`, `SS2` NO = `.5`) and `Local:2:O.Data.*` (`DO0` = `.0`, `DO1` = `.1`, `DO2` = `.2`, `MOTOR F` = `.7`).
- **Clean L5X Formatting:** No `<Comment>` or `<Description>` elements; all user-created tags at Controller scope (`MainProgram` tags empty).

## Importing into RSLogix 5000 v20.05
1. **Recommended (Program Import):** Open a working `1769-L23E-QBFC1B` v20.05 `.ACD` project (e.g., `EET3373Lab10S3.ACD`), **File → Save As** the target project name (`L8S5ERB.ACD`, `L8S6ERB.ACD`, or `L10CapERB.ACD`), then right-click **MainTask → Import Program...** and select the corresponding `*_MainProgram.L5X` (Overwrite `MainProgram`).
2. **Standalone Import:** Open `L8S5ERB.L5X`, `L8S6ERB.L5X`, or `L10CapERB.L5X` directly via **File → Open** and save as `.ACD`.
