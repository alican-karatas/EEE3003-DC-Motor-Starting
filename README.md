# Comparison of Direct-On-Line (DOL) and Controlled Ramp Voltage Starting in a Separately Excited DC Motor

**Course:** EEE 3003 – Electromechanical Energy Conversion  
**University:** Muğla Sıtkı Koçman University, Department of Electrical and Electronics Engineering  
**Lecturer:** Asst. Prof. Rıdvan Keskin  
**Simulation Video:** [Watch on YouTube](https://youtu.be/P9uqBa-OlAQ?si=ZHQhu-1k1zWuaHrl)

## Project Overview
This repository contains the MATLAB/Simulink models and technical report comparing **Direct-On-Line (DOL)** step starting and **Controlled Ramp Voltage (1.5 s)** soft-starting for a separately excited DC motor under **No Load (0%)**, **Half Load (50%)**, and **Full Load (100%)** conditions.

## Motor & Simulation Parameters
* **Armature Voltage (Va):** 240 V
* **Field Voltage (Vf):** 180 V
* **Armature Resistance & Inductance (Ra, La):** 0.4 Ω, 0.012 H
* **Field Resistance & Inductance (Rf, Lf):** 180 Ω, 0.01 H
* **Mutual Inductance (Laf):** 1.8 H
* **Total Inertia (J) & Viscous Friction (Bm):** 0.25 kg·m², 0.02 N·m·s
* **Nominal Load Torque (TL,nom):** 87.6 N·m

## Key Findings (Full Load)
* **Peak Inrush Current:** Reduced from **600.0 A** (DOL) to **70.5 A** (Ramp) — **88.25% reduction**
* **Peak Electromagnetic Torque:** Reduced from **1080.0 N·m** (DOL) to **127.0 N·m** (Ramp) — **88.24% reduction**
* **Steady-State Operating Point:** Both methods converge to **ωm = 122.2 rad/s**, **Ia = 50.02 A**, and **ηarm = 89.17%**.
