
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

<a name="versione-italiana"></a>

# Simulazione ad Eventi Discreti in AnyLogic: Linea di Rettifica Lastre Ceramiche

Repository relativa al progetto di simulazione su una linea di rettifica di lastre ceramiche (160x320 cm) per il corso di **Optimization Methods for Data-Driven Engineering Processes** (Gruppo 07), che integra le specifiche della traccia d'esame con l'implementazione e le analisi di sensitività riportate nel report.

* **Autori:** Antonio Iodice, Lilian Garcenot
* **Contesto Accademico:** Laurea Magistrale in Digital Automation Engineering

## Panoramica del Progetto e Perimetro
Il sistema modella la movimentazione e la rettifica di lastre ceramiche rettangolari (160x320 cm) stoccate a magazzino (`U = 45` unità di carico/piattaforme da `L1 = 10` lastre ciascuna) e trasferite verso l'ingresso linea tramite una flotta di AGV (`V = 3` nella configurazione base):
* **Processo da Traccia:** Movimentazione da magazzino e area `AGV Home` fino all'ingresso linea, scaricamento sequenziale delle lastre sul trasportatore, prima squadratura (`M1`, lato lungo), rotazione a 90 gradi (`R = 2.5 rpm`) e seconda squadratura (`M2`, lato corto), con rilevazione di durata della simulazione, tempo medio di ciclo e tempo medio sul trasportatore (escludendo i tempi di lavorazione alle macchine).
* **Modello ed Estensioni nel Report:** Implementa un modello ibrido in AnyLogic (Process Modeling e Material Handling) con doppia linea parallela (`M1`/`M1_B`, stazioni di rotazione, `M2`/`M2_B`), formazione lotti di imballaggio (45 lastre per pacco), gestione spedizioni e analisi delle metriche di base e di sensitività.

## Analisi Principali e Sensitività
* **Sensitività su Numero di Lastre per Piattaforma (`L1`):** Analizza l'effetto della variazione di `L1` sul compromesso tra frequenza delle missioni AGV, congestione all'ingresso della linea e tempi di ciclo/simulazione.
* **Distanze e Dimensionamento Flotta (Soglia `+10%` di Durata):** Valuta l'incremento delle distanze tra magazzino, inizio linea e area di sosta/flotta AGV, confrontando il dimensionamento della flotta (es. 3 vs 5 AGV) per contenere l'aumento della durata totale entro il 10% rispetto alle condizioni di riferimento.

### Repository Structure
```text
├── docs/                # Problem statement and project report (PDF)
├── models/              # AnyLogic simulation model files (.alp)
└── README.md            # Project documentation
