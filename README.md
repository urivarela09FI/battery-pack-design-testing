# 🔋 Battery Pack Design & Testing (Simscape)

## 📌 Project Overview

This repository contains a system-level MATLAB/Simulink and Simscape Battery model for designing, thermally validating, and charging a lithium-ion battery module. Developed as part of the **MathWorks / Coursera Electrified Systems Design Engineer** certification, the project models a 4P5S module built with **Panasonic UR18650ZTA** cylindrical cells, evaluates constant-power discharge and thermal limits, and tunes a Constant-Current / Constant-Voltage (CC-CV) charging algorithm.

All three project milestones (Module Design, Discharge Behavior, and Charging) were validated in Simulink and passed their corresponding assessments with 100%.

## ⚙️ Design Requirements & Constraints

### Module Architecture (Part 1)
* **Target Nominal Voltage:** ~18 V
* **Cell Mass Constraint:** Total cell mass < 1 kg
* **Objective:** Maximize module capacity while satisfying voltage and mass limits

### Discharge & Thermal Constraints (Part 2)
* **Runtime:** Sustain constant discharge power for **≥ 30 minutes** from full charge
* **Thermal Limit:** Keep cell temperature **< 330 K** at a **305 K** ambient temperature

### Charging Constraints (Part 3)
* **Charge Time:** Reach **95% SOC within 45 minutes** from a fully drained state
* **Thermal Limit:** Keep cell temperature **< 325 K** at a **295 K** ambient temperature

## 🏆 Summary of Validation & Results

### Part 1 — Module Sizing (`4P5S`, Panasonic UR18650ZTA)
| Parameter / Metric | Value | Notes |
| :--- | :--- | :--- |
| Configuration | 4P5S | 4 parallel × 5 series assemblies (`StackingAxis`: `y` / `x`) |
| Nominal Voltage | 18.5 V | 5 × 3.7 V |
| Effective Capacity | 10.6 Ah | 4 × 2.65 Ah (1C discharge test: `-10.6 A` for 1 h) |
| Datasheet Capacity (Battery Builder) | 11.6 Ah | Cumulative cell capacity shown in Battery Builder |
| Cumulative Mass | 0.98 kg | Meets `< 1 kg` constraint |
| Cumulative Energy | 214.6 Wh | Reported in Battery Builder properties |
| Packaging Volume | 0.00047076 m³ | Lumped thermal mass (`LumpedThermalMass`) |

### Part 2 — Constant-Power Discharge
| Case / Metric | Result | Notes |
| :--- | :--- | :--- |
| 200 W Discharge Time | 3455.3 s (~58 min) | Meets `≥ 30 min` requirement |
| 200 W Peak Temperature | 315.9 K (~316 K) | Meets `< 330 K` limit at `305 K` ambient |
| Max Feasible Constant Power | ~325–330 W | Course feedback notes ~330 W max per module |
| 750 W Lawn Mower Scaling | 3 modules in series | Up to 990 W theoretical (neglecting thermal coupling) |

### Part 3 — CC-CV Charging (`21 V` threshold/CV, `0.5 A` cutoff, `295 K` ambient)
| Charging Current (CC) | Time to 95% SOC | Peak Temperature | Status |
| :--- | :--- | :--- | :--- |
| 10.6 A (Baseline) | 3759.4 s (~62.7 min) | 306.1 K (~306 K) | Fails `≤ 45 min` constraint |
| 15.8 A (Tuned) | ~2700 s (45 min) | ~314.5 K | Satisfies both time and thermal limits |

## 📐 System Architecture

### 1. Battery Builder Module Geometry & Properties
![Battery Builder Module](battery_builder.jpg)

*Caption: 3D layout and read-only properties of `ModuleUR1865` in the Battery Builder app (0.98 kg cumulative mass, 11.6 Ah nominal cumulative capacity, 214.6 Wh).*

### 2. CC-CV Charging & Telemetry Model
![Simulink Battery Pack System](battery_pack_system.png)

*Caption: Top-level Simscape testbench with `Charger` block (`t = 1`), `Current Sensor`, `Voltage Sensor`, `Temperature Source` on `AmbH`, `Probe` (`batteryTemperature`, `socCell`), automatic SOC stop logic (`< 0`, `> 1`), and 4-channel `Scope`.*

## 📊 Simulation Results (Tuned `15.8 A` CC-CV)
![Battery Pack Scope Results](BatteryPack_Scope_Results.png)

*Caption: Logged `Current`, `Voltage`, `Temperature`, and `SOC` responses under `15.8 A` CC-CV charging, confirming ~21 V clamping, peak temperature well below 325 K, and ~95% SOC around 45 minutes.*

## 📂 Repository Structure

* `BatteryPackProject.prj` — Simulink Project file managing paths and dependencies.
* `Battery_Pack.slx` — Main Simulink/Simscape testbench model.
* `Module_UR1865_lib.slx` — Custom Simscape library generated from the module (numeric mask values).
* `Module_UR1865.mat` — Local parameter/workspace data.
* `+Batteries/` — Generated Simscape package (`.ssc` and `.svg` files for module and parallel assembly).
* `+Module_UR1865/` & `+Module_UR1865LumpingAdapters/` — Simscape domain/lumping package folders.
* `battery_builder.jpg`, `battery_pack_system.png`, `BatteryPack_Scope_Results.png` — Documentation figures.

## 💻 Software & Toolbox Requirements

* **MATLAB / Simulink:** R2026b (or compatible release)
* **Products Reported by Project Dependency Analyzer:**
  * Simulink
  * Simscape
  * Simscape Battery
* **Additional Testbench Library Context:** Simscape Electrical (for sensors, controlled sources, and charger/cycler blocks used in `Battery_Pack.slx`).

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Open MATLAB and double-click `BatteryPackProject.prj`.
3. Open `Battery_Pack.slx` and configure the `Charger` / `Temperature Source` parameters for the desired test case (discharge, baseline `10.6 A` charge, or tuned `15.8 A` charge).
4. Click **Run** and inspect the `Scope` signals (`Current`, `Voltage`, `Temperature`, `SOC`).
