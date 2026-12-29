# Chahat Bhatia

**M.Sc. Electrical Engineering & Information Technology** — Otto-von-Guericke-Universität Magdeburg, Germany  
Focus: **Power Systems & Grid Integration** · **Energy Storage (BESS) & BMS** · **Embedded Systems (ESP32 / LoRa)**

[LinkedIn](https://www.linkedin.com/in/chahatbhat1a) · [Ouranos Project](https://stratouranos.com/) · [Email](mailto:chahat2000.bhatia@gmail.com)

---

### Open-Source Contributions

| Project | Contribution | Pull Request |
| --- | --- | --- |
| **PyPSA** (`PyPSA/PyPSA`) | Added `distribute_slack` and `slack_weights` support to linear DC power flow (`Network.lpf()` / `SubNetwork.lpf()`), matching `pf()` | [PR #2328](https://github.com/PyPSA/PyPSA/pull/2328) |
| **PyPSA** (`PyPSA/PyPSA`) | Added `omit_mirrored_p1` option to `export_to_netcdf()` to omit redundant `p1 = -p0` series and restore on import | [PR #2329](https://github.com/PyPSA/PyPSA/pull/2329) |
| **PyBaMM** (`pybamm-team/PyBaMM`) | Added per-step `Step capacity [A.h]` and `Step energy [W.h]` variables resetting at each experiment step across legacy & unified modes | [PR #6368](https://github.com/pybamm-team/PyBaMM/pull/6368) |
| **PyBOP** (`pybop-team/PyBOP`) | Saved and restored parameter bounds in `Result.save_data()` / `load_data()` so loaded results plot cost surfaces with default bounds | [PR #1064](https://github.com/pybop-team/PyBOP/pull/1064) |
| **pandapower** (`e2nIEE/pandapower`) | Fixed recycled power-flow (`recycle`) reruns on networks containing HVDC `dcline` elements | [PR #3464](https://github.com/e2nIEE/pandapower/pull/3464) |
| **pvlib-python** (`pvlib/pvlib-python`) | Fixed sign of `dEgdT` term in `fit_desoto_sandia` so fitted `EgRef` and high-temperature PV power match `calcparams_desoto` | [PR #3069](https://github.com/pvlib/pvlib-python/pull/3069) *(Merged)* |

---

### Selected Engineering Projects

* **[PV Hosting Capacity Analysis — CIGRE MV Feeder](https://github.com/chahatbhatia-source/pv-hosting-capacity-analysis)** *(Python, `pandapower`)*  
  Modelled the CIGRE medium-voltage benchmark feeder and evaluated PV hosting limits against voltage and thermal loading constraints.
* **[Ouranos — Altitude-Controlled Wind-Steered Balloon](https://stratouranos.com/)** *(ESP32, C/Arduino, LoRa, GPS, Wokwi)*  
  High-altitude balloon flight controller with barometric/temperature sensing, servo-driven helium venting and ballast release, microSD logging, and two-way LoRa telemetry.
* **Custom Li-ion E-Bike Battery Pack & BMS**  
  Designed and assembled a Li-ion battery pack with BMS; diagnosed and resolved overcurrent cut-outs using live current/voltage telemetry and drivetrain optimization.
* **Electromagnetic Linear Accelerator Prototype**  
  Built a coil-driven linear accelerator exploring power electronics and high-current switching.

---

### Technical Stack

* **Power Systems & Grid:** `pandapower`, `PyPSA`, load flow, PV hosting capacity, HT/LT distribution, SLDs, substation automation, IEC 61850 basics
* **Energy Storage & Batteries:** `PyBaMM`, Li-ion battery packs, BMS, BESS modeling & cycling experiments
* **Embedded & Hardware:** ESP32 (C/Arduino), LoRa telemetry, GPS/barometric/thermal sensors, servo control, Wokwi
* **Tools:** Python, Git, pytest, SAP, Oracle
