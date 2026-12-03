# Ceramic-Slabs-Grinding-Line-
AnyLogic discrete-event simulation of a ceramic slabs grinding line with AGV fleets and parallel conveyors. Sensitivity analysis on batch size L1, transport distance, and fleet sizing (3 vs. 5 AGVs).

# AnyLogic-Ceramic-Slabs-Grinding-Line / Simulazione Linea Rettifica Lastre Ceramiche

[English Version](#english-version) | [Versione Italiana](#versione-italiana)

---

<a name="english-version"></a>
## English Version

# AnyLogic Project Report: Ceramic Slabs Grinding Line

Repository for the discrete-event and material-handling simulation project in **Optimization Methods for Data-Driven Engineering Processes** (Group 07).

* **Authors:** Antonio Iodice, Lilian Garcenot
* **Academic Context:** Master's Degree in Digital Automation Engineering

### Project Overview
Simulation and performance analysis of a ceramic slabs rectification line covering inbound logistics from supplier truck arrival and warehouse storage to dual-line grinding (stations M1/M1_B, 90-degree turn stations, and M2/M2_B), batch packaging (45 slabs per pack), and shipping (10 packs per lorry). The base configuration models 45 platforms with a nominal batch size L1 = 10 slabs (450 slabs total), 3 AGVs, and 1 m/s conveyor speed.

### Key Analyses
* **Base Scenario Evaluation:** Tracks total simulation duration (13,237.41 s), average cycle time (4,299.82 s), average conveyor time (357.18 s), and average platform delivery-to-slab time (2,259.54 s), highlighting buffer accumulation on conveyors.
* **Batch Size Sensitivity (L1 = 1 to 13):** Evaluates the trade-off between AGV trip frequency and line-entrance congestion, showing lower cycle times for smaller batches (L1 = 1 to 4) and steep growth for larger batches (L1 = 9 to 13).
* **Distance and Fleet Sizing Scenarios:** Uses a `DistanceFactor` scaling approach (DF from 1.5 to 10) and compares a 3-AGV fleet against an enhanced 5-AGV fleet, demonstrating that 5 AGVs mitigate bottlenecks at high distance factors (DF >= 8).

### Repository Structure
```text
├── docs/                # Project report (PDF)
├── models/              # AnyLogic simulation model files (.alp)
└── README.md            # Project documentation
