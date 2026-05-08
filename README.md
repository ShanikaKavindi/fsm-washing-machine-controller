# Automatic Washing Machine Controller

## 🚀 Overview
This project implements an **Automatic Washing Machine Controller** using a Finite State Machine (FSM) architecture in SystemVerilog. The controller automates washing operations including filling, washing, draining, spinning, and fault handling.

The design was verified through RTL simulation and waveform analysis.

---

## 🧠 FSM States
The controller operates using the following states:

- IDLE
- FILL
- WASH
- DRAIN_1
- SPIN
- DRAIN_2
- FAULT

---

## ⚙️ Features
- FSM-based RTL design
- Three-procedure FSM architecture
- Door-open fault detection
- Cancel operation handling
- Rewash cycle support
- Counter-based timing control
- RTL simulation & verification

---

## 🛠 Technologies Used
- SystemVerilog
- RTL Design
- GTKWave
- Verilator
- OpenROAD (ASIC flow exploration)

---

## 🧪 Simulation & Verification
The controller was verified through RTL simulation and waveform analysis.

### ✔ Verified Operations
- State transitions
- Washing cycle flow
- Counter operations
- Fault handling
- Control signal behavior

---

## 📂 Project Structure

```text
Automatic-Washing-Machine-Controller/
│
├── washer_ctrl.sv
├── report.pdf
├── state_diagram.png
├── simulation_waveform.png
└── README.md
