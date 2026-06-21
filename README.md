# Water Dance LED Chaser (NE555 + CD4017)

An eye-catching electronics project that creates a sequential "water flow" or "dancing" light effect using a classic dual-IC setup. This repository contains the complete PCB design files, hardware schematic, and manufacturing data.

## 📌 Features
* **Dynamic LED Chasing:** Recreates a smooth, sequential fluid animation across multiple LEDs.
* **Adjustable Speed:** Features an adjustable clock rate (via potentiometer/resistors) to change the "dancing" pace.
* **Dual-IC Architecture:** Built using the ultra-reliable NE555 Timer and a CD4017 Decade Counter.
* **Compact PCB Layout:** Optimized trace routing and component layout for a clean, professional aesthetic.

---

## ⚡ How It Works

The circuit functions in two primary stages:

1. **The Clock Generator (NE555):** Configured in **Astable Multivibrator mode**, the NE555 continuously generates square wave pulses. The frequency of these pulses (which determines the speed of the animation) can be adjusted by varying the RC network values.
2. **The Decade Counter (CD4017):** The square wave output from the NE555 is fed directly into the clock input pin of the CD4017. With every arriving pulse, the CD4017 shifts its output high to the next sequential pin ($Q_0 \rightarrow Q_1 \rightarrow Q_2 \dots$), turning on one LED at a time and mimicking a fluid "water dance" movement.

---

## 📂 Repository Structure

* `Schematic_waterflow_...pdf` — Complete schematic diagram.
* `PCB_PCB_waterflow_...pdf` — Board layout documentation.
* `BOM_waterflow_...csv` — Detailed Bill of Materials with values and packages.
* `Gerber_waterflow_PCB_...zip` — Production-ready manufacturing files.
* `SCH_*.json` / `PCB_*.json` — Project design source files.

---

## 🛠️ Key Components

| Component Reference | Description |
| --- | --- |
| **U1** | NE555 Timer IC |
| **U2** | CD4017 Decade Counter IC |
| **LED1 - LED10** | Output LEDs (Water Dance Sequence) |
| **R / C Networks** | Timing resistors/capacitors & LED current limiters |
| **CONN** | DC Power Input Terminals (typically 5V - 9V) |

*For exact values and footprint options, please check the full `BOM_waterflow_*.csv` file.*

---

## 🚀 Manufacturing Instructions

1. Download the latest `Gerber_waterflow_PCB_*.zip` file from this repository.
2. Upload the zip directly to a fabrication house of your choice (e.g., JLCPCB, PCBWay).
3. Use the `Schematic_*.pdf` or `BOM_*.csv` file as your reference guide during component assembly and soldering.

---

## 📄 License
This project is open-source. Feel free to clone, modify, build, and use it for educational, hobbyist, or personal projects!
