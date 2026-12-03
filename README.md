# Ceramic-Slabs-Grinding-Line-
AnyLogic discrete-event simulation of a 160x320 cm ceramic slabs grinding line with AGV fleets, M1/M2 stations, and rotation. Sensitivity analysis on batch size L1, distances, and fleet sizing across problem statement and report.

# AnyLogic-Ceramic-Slabs-Grinding-Line / Simulazione Linea Rettifica Lastre Ceramiche

[English Version](#english-version) | [Versione Italiana](#versione-italiana)

---

<a name="english-version"></a>
## English Version

# AnyLogic Discrete-Event Simulation: Ceramic Slabs Grinding Line

Repository for the simulation project on a ceramic slabs rectification line (160x320 cm slabs) in **Optimization Methods for Data-Driven Engineering Processes** (Group 07), aligning the problem statement specifications with the simulation and sensitivity analysis documented in the project report.

* **Authors:** Antonio Iodice, Lilian Garcenot
* **Academic Context:** Master's Degree in Digital Automation Engineering

### Project Overview and Scope
The system models the transport and rectification of rectangular ceramic slabs (160x320 cm) stored in a warehouse (`U = 45` loading units/platforms of `L1 = 10` slabs each) and moved toward the grinding line by an AGV fleet (`V = 3` in the baseline):
* **Core Statement Process:** Movement from the warehouse and `AGV Home` parking area to the line entrance, sequential slab unloading onto the conveyor, first squaring machine (`M1`, long side), 90-degree rotation (`R = 2.5 rpm`), and second squaring machine (`M2`, short side), tracking simulation duration, average cycle time, and average time spent on the conveyor (excluding machine processing times).
* **Report Model and Scenario Extensions:** Implements a hybrid Process Modeling and Material Handling model in AnyLogic featuring dual parallel processing lines (`M1`/`M1_B`, turn stations, `M2`/`M2_B`), batch packaging (45 slabs per pack), shipping logistics, and baseline performance metrics alongside sensitivity studies.

### Key Analyses and Sensitivity Studies
* **Batch Size Sensitivity (`L1`):** Examines how varying the number of slabs per platform affects congestion at the line entrance, AGV trip frequency, and cycle/simulation times.
* **Distance and Fleet Sizing (`+10%` Duration Threshold):** Evaluates increased transport distances between warehouse, line entry, and AGV parking/fleet operations, comparing fleet configurations (such as 3 vs. 5 AGVs) to keep total simulation duration within a 10% increase over reference conditions.

### Repository Structure
```text
├── docs/                # Problem statement and project report (PDF)
├── models/              # AnyLogic simulation model files (.alp)
└── README.md            # Project documentation
