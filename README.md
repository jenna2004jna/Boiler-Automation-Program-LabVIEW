# Boiler Automation Program — LabVIEW

An industrial-style Boiler Automation simulation implemented in NI LabVIEW. This VI demonstrates a safe start-up and shutdown sequence, burner control logic, and interlocks with a clear front-panel operator interface.

---

## 🔹 Project Overview

The Boiler Automation Program simulates and controls boiler start-up/shutdown sequencing and safety interlocks typical of a Boiler Management System (BMS). It’s implemented as a state-machine with front-panel controls to emulate operator actions and sensors.

---

## 🖥 User Interface Components

1. Boiler Controls
   - RESET button: initialize system to Idle
   - Start Sequence button: begin automated ignition workflow
   - Pilot button: enable pilot flame stage
   - Shutdown button: execute safe turn-off sequence
   - Fuel Control Valve Position Knob (% open): adjust main fuel valve (0–100%)

2. Boiler Simulation Controls
   - Flame Sensor Value Slider (%): simulated detected flame strength
   - Run Interlock Switch (Closed/Open): safety permission
   - Forced Draft Fan Toggle (ON/OFF): control air supply fan
   - STOP Control: halt VI execution

3. Boiler Status Indicators
   - Status string display
   - Boolean lamps for Primary Fan, Natural Gas Valve, Pilot, Fuel Valve, Forced Draft Fan
   - Time Count Indicator: shows sequence progress/timing

---

## 🧠 Logic & Architecture

- While Loop with Shift Registers to retain runtime state (valve positions, running state, timers)
- Case-Structure state machine implementing:
  - Idle — wait for interlock closed
  - Start Sequence — fan ON → gas valve enable
  - Pilot Stage — check flame sensor > threshold
  - Main Fuel Stage — enable fuel valve based on knob position
  - Running — continuously monitor flame and interlocks
  - Shutdown — close valves → fans OFF
  - Reset
- Safety logic:
  - Fuel valve will not open unless Forced Draft Fan = ON, Run Interlock = Closed, and pilot flame detected
  - Automatic alarm on low flame detection during run

---

## 🚀 How to Run

1. Open `Boiler.vi` in LabVIEW (LabVIEW 2020 or later recommended).  
2. Ensure `Run Interlock` = Closed.  
3. Press `Start Sequence`.  
4. Enable `Pilot` and adjust `Flame Sensor` slider to simulate ignition.  
5. Rotate `Fuel Valve Position` knob to feed fuel as required.  
6. Test `Shutdown` and `Reset` operations.  
7. Use `STOP` to end VI execution.

---

## 📂 Files Included

- `Boiler.vi` — Main VI (front panel and block diagram)  
- `Controls/` — custom switches, knobs, and indicators  
- `SubVIs/` — sequence timer, flame-check, initialization helpers  
- `images/image_1.png` — front-panel screenshot (included)

---

## 🛠 Requirements

- NI LabVIEW 2020 or later  
- Windows PC  
- NI Runtime (only required if running an EXE build)

---

## 📚 Learning Outcomes

- Implementing state-machine sequencing in LabVIEW  
- Interlock and safety logic design  
- Front-panel UI design and event handling  
- Real-time monitoring and alarm handling  
- Basics of sequential control used in process automation

---

## 🔮 Future Improvements

- Add PID temperature control for closed-loop firing  
- Data logging (valve %, flame %, timestamps) → CSV or database  
- Persistent fault/inventory history screen  
- Hardware integration (Arduino/PLC/CAN) for real actuators and sensors  
- Remote HMI/dashboard and trend plots

---

## 📸 Screenshot

Front-panel screenshot (included in this repository):

![Front Panel Screenshot](image_1.png)

(If the image doesn't display, ensure `images/image_1.png` exists in the repository and the path is correct.)

---

## 📢 Conclusion

This project demonstrates the suitability of LabVIEW for control-oriented, safety-critical sequencing tasks such as boiler start-up/shutdown procedures. It’s a compact learning exercise in interlocks, state machines, and operator UI design for industrial applications.

---

Developed by: Jenna — Embedded enthusiast (jenna2004jna)
