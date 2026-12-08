# EET3373 Lab 11 Capstone Report: Program Control Instructions (`MCR`, Subroutines, and `JMP`/`LBL`)

**Project Name:** `Program_Demo`  
**Platform:** Allen-Bradley CompactLogix `1769-L23E-QBFC1B` (RSLogix 5000 v20.05) on Amatrol 990-PAB53 Trainer  

---

## 1. Case Scenario Description

### Industrial Application: Automated Multi-Stage Batch Packaging Conveyor Line
An industrial bulk-packaging line fills and indexes containers in **batches of 3** using a timed **Hopper Filler Valve (`DO2`)** and a **Conveyor Belt Motor (`MOTOR F`)**. The line must support normal **Automatic Batch Production**, a **Maintenance/Service Bypass Mode** for manual belt jogging and fault/batch reset, and **hard safety interlocks** for Emergency Stop (`PB2`, NC) and Conveyor Overload/Jam (`SS2`).

### Why All Three Program Control Instructions Are Required
This design intentionally separates and contrasts all three Logix5000 program control mechanisms without violating Rockwell Automation's safety guidelines (no `JMP` crosses an `MCR` boundary):

1. **Master Control Relay (`MCR` Zone — `MainRoutine` Rungs 11–15):**
   - Guards all physical motion/dispensing outputs (**Hopper Valve `DO2`** and **Conveyor Motor `Data.7`**) and the retentive **Batch Counter (`CTU`)**.
   - When E-Stop (`PB2` NC) is pressed or an Overload Fault is active, `MCR_Permissive` goes `FALSE`:
     - **Non-retentive outputs** (`OTE` for Hopper and Motor) are **forced OFF immediately**.
     - **Retentive instructions** (`CTU` `Batch_Counter`) **preserve their accumulated count** (`ACC`) across an E-Stop so production can safely resume and finish the remaining units in the batch without double-filling or losing count.
   - Critical alarm indicators (`DO0` Bell, `DO1` Beacon) sit **outside** the `MCR` zone so operators retain full fault and batch-complete visibility during shutdown.
2. **Jump / Label (`JMP`/`LBL` — `MainRoutine` Rungs 5–8):**
   - Controlled by the **Auto / Maintenance Mode Selector (`SS1`)**.
   - When switched to **Maintenance Mode (`SS1 = 1`)**, `JMP(MAINT_BYPASS)` skips the Auto Start rung and the `Auto_Batch` subroutine call entirely, jumping directly to `LBL(MAINT_BYPASS)` to enable **Manual Conveyor Jog** (`PB1`) and **Service Reset** while preventing automatic timed batch cycles from executing.
   - Unlike `MCR` (which scans rungs with rung-condition-in = `FALSE`), `JMP` completely bypasses scanning the Auto production rungs to save scan time and isolate mode logic.
3. **Subroutines (`JSR` — Three Modular Routines):**
   - **`Auto_Batch`:** Runs the two-stage timed cycle per container (**Stage 1:** 3.0 s Hopper Fill via `Fill_Timer`; **Stage 2:** 2.0 s Conveyor Index via `Index_Timer`), generating `Cycle_Done_Pulse` to increment `Batch_Counter` up to `PRE = 3`.
   - **`Fault_Alarm`:** Called whenever `SS2` (Overload/Jam) closes or `Fault_Latched` is active. Latches `Fault_Latched` and runs a dual-timer **1 Hz (0.5 s ON / 0.5 s OFF) beacon flasher** (`Flash_Off_Tmr` + `Flash_On_Tmr`).
   - **`System_Reset`:** Called only in **Maintenance Mode (`SS1 = 1`)** with **Overload Cleared (`SS2 = 0`)** when pressing `PB1` while a fault is latched or a batch is complete. Resets `Fault_Latched`, `Auto_Run`, `Batch_Counter`, and all timers, and latches `Reset_Block` until `PB1` is released so the conveyor cannot accidentally jog on the same button press that acknowledges a fault.

---

## 2. Physical I/O & Controller Tag Tables

### Verified 990-PAB53 Physical I/O (Direct Addressing)
| Panel Device | PLC Address | Contact Type | Function |
| --- | --- | --- | --- |
| `PB1` | `Local:1:I.Data.0` | NO (Momentary) | **Auto (`SS1=0`):** Start Batch Cycle<br>**Maint (`SS1=1`):** Acknowledge/Reset (when faulted or batch done), or Manual Motor Jog (when clear) |
| `PB2` | `Local:1:I.Data.1` | **NC** (`1`=Rest, `0`=Pressed) | Master Safety E-Stop / Stop (controls `MCR_Permissive`) |
| `SS1` | `Local:1:I.Data.4` | NO (Maintained) | Mode Selector: Left (`0`) = Auto Batch, Right (`1`) = Maintenance Bypass (`JMP`) |
| `SS2` | `Local:1:I.Data.5` | NO (Maintained) | Overload / Conveyor Jam Sensor (`PS1`): Right (`1`) = Overload Fault |
| `DO0` | `Local:2:O.Data.0` | Output | Alarm Bell (steady ON during latched fault) |
| `DO1` | `Local:2:O.Data.1` | Output | Beacon: **1 Hz Flashing** on Fault; **Steady ON** on Batch Complete (`ACC = 3`) |
| `DO2` | `Local:2:O.Data.2` | Output | Hopper Filler Solenoid (ON for 3.0 s per unit in Auto Stage 1; inside MCR) |
| `MOTOR` (`F`) | `Local:2:O.Data.7` | Output | Conveyor Motor Forward (ON for 2.0 s per unit in Auto Stage 2, or Maint Jog; inside MCR) |

### Controller-Scoped Tags (`MainProgram` Tags Empty)
| Tag Name | Data Type | Preset / Initial | Purpose |
| --- | --- | --- | --- |
| `Auto_Run` | `BOOL` | `0` | Latched active Auto Batch cycle |
| `Fault_Latched` | `BOOL` | `0` | Latched Overload/Jam fault flag |
| `MCR_Permissive` | `BOOL` | `0` | Master Safety OK (`PB2` closed AND `SS2=0` AND `Fault_Latched=0`) |
| `Maint_Jog_Cmd` | `BOOL` | `0` | Maintenance manual jog command |
| `Cycle_Done_Pulse` | `BOOL` | `0` | Single-scan pulse at end of each 5.0 s fill+index cycle |
| `Reset_Block` | `BOOL` | `0` | Anti-lurch interlock blocking jog/start until `PB1` is released after reset |
| `Fill_Timer` | `TIMER` | `PRE = 3000` ms | Stage 1 hopper fill timer (3.0 s) |
| `Index_Timer` | `TIMER` | `PRE = 2000` ms | Stage 2 conveyor index timer (2.0 s) |
| `Flash_Off_Tmr` | `TIMER` | `PRE = 500` ms | Alarm beacon 0.5 s OFF half-cycle |
| `Flash_On_Tmr` | `TIMER` | `PRE = 500` ms | Alarm beacon 0.5 s ON half-cycle |
| `Batch_Counter` | `COUNTER` | `PRE = 3` | Retentive container batch counter (inside MCR zone) |

---

## 3. Annotated Ladder Logic Diagram

### Routine 1: `MainRoutine` (Main Program Routine)

```text
--- SECTION 1: SAFETY, FAULT ALARM & SERVICE RESET SUBROUTINES ---

Rung 0  [Call Fault_Alarm subroutine whenever SS2 overload closes or Fault_Latched is active]
|--+---] [ Local:1:I.Data.5 (SS2) ---+---[ JSR: Fault_Alarm (0) ]---------------------------|
|  +---] [ Fault_Latched ------------+

Rung 1  [Call System_Reset in Maint Mode (SS1=1), SS2 clear, PB1 pressed, if Fault or Batch Done]
|---] [ Local:1:I.Data.4 ---]/[ Local:1:I.Data.5 ---] [ Local:1:I.Data.0 ---+--] [ Fault_Latched --+---[ JSR: System_Reset (0) ]---|
                                                                            +--] [ Batch_Counter.DN +

Rung 2  [Clear Reset_Block anti-lurch interlock once PB1 is released]
|---]/[ Local:1:I.Data.0 (PB1) ---------------------------------------------( U ) Reset_Block -------|

Rung 3  [Evaluate Master Safety Permissive: NC PB2 closed AND SS2 clear AND no latched fault]
|---] [ Local:1:I.Data.1 (PB2 NC) ---]/[ Local:1:I.Data.5 ---]/[ Fault_Latched ---( ) MCR_Permissive |

Rung 4  [Immediately cancel Auto_Run on any Safety/MCR drop or when Batch of 3 completes]
|--+---]/[ MCR_Permissive -----------+--------------------------------------( U ) Auto_Run ----------|
|  +---] [ Batch_Counter.DN ---------+


--- SECTION 2: MODE DISPATCH VIA JMP / LBL (OUTSIDE MCR ZONE) ---

Rung 5  [JMP over Auto Batch logic when SS1 is switched Right to Maintenance Mode]
|---] [ Local:1:I.Data.4 (SS1) ---------------------------------------------[ JMP: MAINT_BYPASS ]----|

Rung 6  [Auto Mode Only: Latch Auto_Run on PB1 press if safe, batch not done, and not reset-blocked]
|---] [ MCR_Permissive ---]/[ Batch_Counter.DN ---] [ Local:1:I.Data.0 ---]/[ Reset_Block ---( L ) Auto_Run |

Rung 7  [Auto Mode Only: Execute Auto_Batch timed fill/index sequencer subroutine]
|---------------------------------------------------------------------------[ JSR: Auto_Batch (0) ]--|

Rung 8  [LBL Target: Maintenance Manual Jog command (PB1 held while SS1=1 and safe)]
|---[ LBL: MAINT_BYPASS ]---] [ Local:1:I.Data.4 ---] [ MCR_Permissive ---] [ Local:1:I.Data.0 ---]/[ Reset_Block ---( ) Maint_Jog_Cmd |


--- SECTION 3: CRITICAL INDICATORS (OUTSIDE MCR SO ALARMS REMAIN VISIBLE) ---

Rung 9  [Alarm Bell DO0: Steady ON whenever Fault_Latched is active]
|---] [ Fault_Latched ------------------------------------------------------( ) Local:2:O.Data.0 ----|

Rung 10 [Beacon DO1: 1 Hz Flashing on Fault, OR Steady ON when Batch of 3 is Complete]
|--+---] [ Fault_Latched ---] [ Flash_Off_Tmr.DN ---+-----------------------( ) Local:2:O.Data.1 ----|
|  +---]/[ Fault_Latched ---] [ Batch_Counter.DN ---+


--- SECTION 4: MASTER CONTROL RELAY (MCR) SAFETY SHUTDOWN ZONE ---

Rung 11 [OPEN MCR ZONE: Active only when MCR_Permissive = 1]
|---] [ MCR_Permissive -----------------------------------------------------[ MCR ]------------------|

Rung 12 [Hopper Valve DO2 (Non-Retentive): ON during Auto Fill Stage 1; forced OFF when MCR drops]
|---]/[ Local:1:I.Data.4 ---] [ Auto_Run ---]/[ Fill_Timer.DN --------------( ) Local:2:O.Data.2 ----|

Rung 13 [Conveyor Motor F (Non-Retentive): Auto Index Stage 2 OR Maint Jog; forced OFF when MCR drops]
|--+---]/[ Local:1:I.Data.4 ---] [ Auto_Run ---] [ Fill_Timer.DN ---]/[ Index_Timer.DN ---+--( ) Local:2:O.Data.7 |
|  +---] [ Local:1:I.Data.4 ---] [ Maint_Jog_Cmd -----------------------------------------+

Rung 14 [Batch Counter (Retentive): Counts to 3 containers; RETAINS ACC count across MCR E-Stop!]
|---]/[ Local:1:I.Data.4 ---] [ Cycle_Done_Pulse ---------------------------[ CTU: Batch_Counter, PRE=3 ]---|

Rung 15 [CLOSE MCR ZONE (Unconditional)]
|---------------------------------------------------------------------------[ MCR ]------------------|
```

### Routine 2: `Auto_Batch` (Subroutine — Timed 2-Stage Container Sequencer)

```text
Rung 0  [Stage 1: Time Hopper Fill for 3.0 s while Auto_Run is active]
|---] [ Auto_Run ---]/[ Cycle_Done_Pulse -----------------------------------[ TON: Fill_Timer, PRE=3000 ]---|

Rung 1  [Stage 2: After Fill completes, time Conveyor Index for 2.0 s]
|---] [ Auto_Run ---] [ Fill_Timer.DN --------------------------------------[ TON: Index_Timer, PRE=2000 ]--|

Rung 2  [Generate single-scan Cycle_Done_Pulse when Index completes to trigger CTU and reset timers]
|---] [ Index_Timer.DN -----------------------------------------------------( ) Cycle_Done_Pulse ----|
```

### Routine 3: `Fault_Alarm` (Subroutine — Overload Latch & 1 Hz Beacon Flasher)

```text
Rung 0  [Latch Fault_Latched immediately when SS2 (Overload/Jam) closes]
|---] [ Local:1:I.Data.5 (SS2) ---------------------------------------------( L ) Fault_Latched -----|

Rung 1  [Flasher OFF half-cycle (0.5 s)]
|---] [ Fault_Latched ---]/[ Flash_On_Tmr.DN -------------------------------[ TON: Flash_Off_Tmr, PRE=500 ]-|

Rung 2  [Flasher ON half-cycle (0.5 s); Flash_Off_Tmr.DN drives Beacon DO1 at 1 Hz]
|---] [ Flash_Off_Tmr.DN ---------------------------------------------------[ TON: Flash_On_Tmr, PRE=500 ]--|
```

### Routine 4: `System_Reset` (Subroutine — Controlled Maintenance Reset)

```text
Rung 0  |-------------------------------------------------------------------( U ) Fault_Latched -----|
Rung 1  |-------------------------------------------------------------------( U ) Auto_Run ----------|
Rung 2  |-------------------------------------------------------------------[ RES: Batch_Counter ]---|
Rung 3  |-------------------------------------------------------------------[ RES: Fill_Timer ]------|
Rung 4  |-------------------------------------------------------------------[ RES: Index_Timer ]-----|
Rung 5  |-------------------------------------------------------------------[ RES: Flash_Off_Tmr ]---|
Rung 6  |-------------------------------------------------------------------[ RES: Flash_On_Tmr ]----|
Rung 7  |-------------------------------------------------------------------( L ) Reset_Block -------|
```

---

## 4. Live Instructor Demonstration Script (990-PAB53 Trainer)

1. **Initial Ready State (`SS1 = Left`, `SS2 = Left`, `PB2` untouched):**
   - Point out that all outputs (`DO0`, `DO1`, `DO2`, `MOTOR`) are OFF and `MCR_Permissive = 1`.
2. **Demonstrate `Auto_Batch` Subroutine & `MCR` Retentive E-Stop Behavior:**
   - Press `PB1` momentarily → **Container #1** begins: `DO2` (Hopper) lights for **3.0 s**, then `MOTOR` runs for **2.0 s**, and `Batch_Counter.ACC` increments to `1`.
   - Mid-way through **Container #2**, press **`PB2` (NC E-Stop)** → `MCR` zone drops immediately! Point out that **Hopper `DO2` and `MOTOR` stop instantaneously**, while **`Batch_Counter.ACC` stays retentively at `1`**!
   - Release `PB2` and press `PB1` → line resumes cleanly and completes Containers #2 and #3.
   - At `ACC = 3` (`Batch_Counter.DN = 1`), the line halts automatically and **`DO1` (Beacon) turns steady ON** (Batch Complete). Pressing `PB1` in Auto Mode will not restart until reset.
3. **Demonstrate `JMP`/`LBL` Maintenance Bypass & `System_Reset` Subroutine:**
   - Flip **`SS1` Right** (`1`) → `JMP(MAINT_BYPASS)` skips Auto Batch rungs cleanly.
   - Press & hold **`PB1`** → `System_Reset` clears `Batch_Counter` (`ACC = 0`) and turns `DO1` OFF; point out that **`Reset_Block` prevents the motor from jogging** until `PB1` is released.
   - Release `PB1`, then press & hold **`PB1`** again → **Conveyor `MOTOR` jogs manually** while held (while Hopper `DO2` stays locked out).
   - While jogging, press **`PB2` (E-Stop)** → `MCR` zone immediately cuts the motor.
4. **Demonstrate `Fault_Alarm` Subroutine, Overload Priority & 1 Hz Flashing Beacon:**
   - Flip `SS1` Left (`0`) and start a cycle with `PB1`, then flip **`SS2` Right (`1` = Overload/Jam)**:
     - `Fault_Alarm` latches `Fault_Latched`, drops the `MCR` zone (Hopper & Motor stop immediately), sounds **`DO0` (Bell steady ON)**, and flashes **`DO1` (Beacon at 1 Hz)**.
   - Flip `SS2` back Left (`0`) → alarm remains latched and flashing; motor cannot start in Auto or Maint Mode.
   - Flip `SS1` Right (`1`) and press `PB1` momentarily → `System_Reset` clears the fault, silencing `DO0` and `DO1`. Return `SS1` Left (`0`) → system is ready for the next batch!
