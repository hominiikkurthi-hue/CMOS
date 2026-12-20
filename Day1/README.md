# Day 1: NMOS Drain Current (Id) vs Drain-to-Source Voltage (Vds)

## 1. Introduction

This repository documents my Day 1 learning and hands-on practical exercises in **CMOS Circuit Design and SPICE Simulation using Ngspice and the Sky130 PDK**.

The main focus of this day is to understand NMOS transistor characteristics, analyse the relationship between drain current (Id) and drain-to-source voltage (Vds), and explore the different operating regions of an NMOS transistor.

Through circuit-level simulations, I learned how to create SPICE netlists, configure transistor models, execute simulations and analyse the resulting waveforms.

The experiments provide a foundation for understanding MOSFET operation and transistor-level CMOS circuit design.

---

## 2. Objectives

- Understand the fundamentals of circuit design.
- Learn the basics of SPICE simulation.
- Understand NMOS transistor structure and operation.
- Study the relationship between drain current (Id) and drain-to-source voltage (Vds).
- Analyse the resistive (linear) and saturation regions.
- Understand the importance of threshold voltage (Vth).
- Learn how to write and execute SPICE netlists.
- Perform NMOS transistor simulations using Ngspice and Sky130 PDK.
- Observe and analyse simulation waveforms.

---

## 3. Tools and Technologies Used

| Tool / Technology | Purpose |
|---|---|
| Ngspice | Circuit simulation |
| Sky130 PDK | NMOS and PMOS transistor models |
| Ubuntu Linux | Simulation environment |
| SPICE | Circuit description and simulation language |
| Terminal | Executing simulation commands |
| Xschem | Schematic capture (where applicable) |

---

## 4. Introduction to NMOS Transistor

An NMOS (N-channel Metal Oxide Semiconductor) transistor is a voltage-controlled semiconductor device commonly used in CMOS integrated circuits.

It consists of four terminals:

1. **Gate (G):** Controls the formation of the conducting channel.
2. **Drain (D):** Terminal through which conventional drain current enters the NMOS.
3. **Source (S):** Terminal through which conventional current leaves the NMOS.
4. **Body (B):** Semiconductor substrate terminal.

An NMOS transistor is generally fabricated using a P-type substrate with two heavily doped N+ regions forming the source and drain.

### Working Principle

- When the gate-to-source voltage (Vgs) is below the threshold voltage (Vth), the transistor is normally OFF.
- When Vgs exceeds Vth, an inversion channel forms beneath the gate.
- This channel allows current to flow between the drain and source when a suitable Vds is applied.
- Increasing Vgs generally increases the channel strength and drain current.

---

## 5. NMOS Drain Current (Id) vs Drain-to-Source Voltage (Vds)

The drain current (Id) is the current flowing through the drain and source terminals of an NMOS transistor.

The drain-to-source voltage is defined as:

**Vds = Vd - Vs**

The gate-to-source voltage is:

**Vgs = Vg - Vs**

The Id-Vds characteristics describe how the drain current changes with Vds for different fixed values of Vgs.

### Important Parameters

- **Vgs:** Gate-to-source voltage.
- **Vds:** Drain-to-source voltage.
- **Vth:** Threshold voltage.
- **Id:** Drain current.
- **W:** Channel width.
- **L:** Channel length.

### NMOS Operating Regions

An NMOS transistor mainly operates in three regions.

#### A. Cut-off Region

Condition:

**Vgs < Vth**

- The transistor is OFF.
- No strong inversion channel is formed.
- Ideally, drain current is zero.
- In practical devices, a small subthreshold leakage current may exist.

<img width="160" height="181" alt="image" src="https://github.com/user-attachments/assets/8b01f1cf-ed26-4350-8d02-0ffc574b5e8a" />


#### B. Resistive (Linear or Triode) Region

Conditions:

**Vgs > Vth**

**0 < Vds < Vgs - Vth**

- The transistor is ON.
- A conducting channel exists between drain and source.
- Drain current increases with Vds.
- The transistor behaves approximately like a voltage-controlled resistor for sufficiently small Vds.

Drain current equation for the long-channel ideal MOSFET model:

**Id = μnCox(W/L)[(Vgs - Vth)Vds - Vds²/2]**

#### C. Saturation Region

Condition:

**Vgs > Vth**

**Vds ≥ Vgs - Vth**

- The channel becomes pinched off near the drain.
- Drain current becomes approximately constant with increasing Vds in the ideal long-channel model.
- The current is mainly controlled by Vgs.
- This region is important in amplifier circuit design.

Ideal drain current equation:

**Id = (1/2)μnCox(W/L)(Vgs - Vth)²**

Where:

- μn = Electron mobility.
- Cox = Gate oxide capacitance per unit area.
- W = Channel width.
- L = Channel length.

*Note: These equations describe an ideal long-channel MOSFET. Actual Sky130 transistor behaviour can differ because of short-channel effects, mobility degradation and channel-length modulation.*

---

## 6. NMOS Resistive Region and Saturation Region of Operation

Understanding the resistive and saturation regions is important for analysing transistor behaviour.

### Resistive Region

When Vgs is greater than Vth and Vds is relatively small, the NMOS operates in the resistive region.

Characteristics:
- The transistor is in the ON state.
- A continuous inversion channel is present.
- Drain current increases with drain-to-source voltage.
- The transistor can be used as a voltage-controlled resistor.

### Saturation Region

When Vds reaches or exceeds Vgs - Vth, the NMOS enters saturation.

Characteristics:
- The channel is pinched off near the drain.
- Drain current is approximately constant in the ideal model.
- Drain current is mainly dependent on gate-to-source voltage.
- This operating region is useful in analog amplifier circuits.

### Comparison

| Parameter | Resistive Region | Saturation Region |
|---|---|---|
| Operating condition | Vds < Vgs - Vth | Vds ≥ Vgs - Vth |
| Channel | Continuous | Pinched off near drain |
| Drain current | Depends on Vds and Vgs | Mainly depends on Vgs |
| Resistance | Relatively low | Higher small-signal output resistance |
| Application | Switching ON state | Amplifier circuits |

---

## 7. Introduction to SPICE

SPICE stands for **Simulation Program with Integrated Circuit Emphasis**.

It is a widely used simulation tool for analysing electronic circuits before implementing them in hardware.

SPICE allows designers to simulate:
- Resistors and capacitors.
- Diodes.
- MOSFET transistors.
- Voltage and current sources.
- Analog and digital-related circuit behaviour.

### What is Ngspice?

Ngspice is an open-source SPICE simulator used for analysing electronic circuits.

It supports different types of analyses, including:

- DC Analysis
- AC Analysis
- Transient Analysis
- Operating Point Analysis

### Common SPICE Commands

| Command | Purpose |
|---|---|
| `.include` | Includes an external model or netlist file |
| `.param` | Defines simulation parameters |
| `.model` | Defines a device model |
| `.dc` | Performs DC sweep analysis |
| `.tran` | Performs transient analysis |
| `.ac` | Performs AC analysis |
| `.op` | Calculates the DC operating point |
| `.control` | Starts a control block |
| `plot` | Displays simulation waveforms |
| `.end` | Ends the SPICE netlist |

---

## 8. Sky130 PDK Introduction

Sky130 is an open-source 130 nm process design kit used for learning and developing semiconductor circuits.

It provides:
- NMOS and PMOS transistor models.
- Device model parameters.
- Standard cell libraries.
- Process information.
- Technology-related design files.

The Sky130 PDK allows students and engineers to explore transistor-level circuit design and simulation using open-source EDA tools.

---

## 9. Practical Experiments

### Experiment 1: Introduction to Circuit Design and SPICE Simulations

**Objective:**

To understand basic circuit design concepts and learn how to perform simulations using Ngspice.

**Activities:**
- Explore the Ngspice simulation environment.
- Understand SPICE netlist structure.
- Identify circuit components and their connections.
- Learn how to include model files.
- Execute basic simulation commands.

**Learning:**

Understood the basic workflow of describing an electronic circuit using a SPICE netlist and analysing its simulation output.

### Experiment 2: NMOS Drain Current (Id) vs Drain-to-Source Voltage (Vds)

**Objective:**

To analyse the relationship between drain current and drain-to-source voltage.

**Activities:**
- Create the NMOS test circuit.
- Apply gate and drain voltage sources.
- Perform DC sweep analysis.
- Observe drain current variations.
- Study Id-Vds characteristics for different Vgs values.

**Learning:**

Understood how drain current changes with Vds and how gate voltage affects NMOS current characteristics.

### Experiment 3: NMOS Resistive Region and Saturation Region of Operation

**Objective:**

To understand the operating regions of an NMOS transistor.

**Activities:**
- Study NMOS operation in the resistive region.
- Observe the transition into saturation.
- Compare drain current in both regions.
- Understand the role of Vgs and Vds.
- Analyse the operating characteristics using simulation.

**Learning:**

Understood the difference between the resistive and saturation regions and the conditions required for each operating mode.

### Experiment 4: Introduction to SPICE

**Objective:**

To understand SPICE fundamentals and develop practical simulation skills.

**Activities:**
- Learn SPICE netlist syntax.
- Understand voltage source definitions.
- Study transistor model inclusion.
- Execute Ngspice commands.
- Plot and interpret simulation results.

**Learning:**

Gained practical knowledge of SPICE netlists, simulation commands and waveform analysis.

---

## 10. Simulation Workflow

The general workflow followed during the practical exercises:

1. Open the Ubuntu terminal.
2. Navigate to the working directory.
3. Create or edit the SPICE netlist.
4. Include the required Sky130 transistor model files.
5. Define voltage sources and transistor connections.
6. Configure the required DC sweep or other analysis.
7. Execute the simulation using Ngspice.
8. Plot and analyse the simulation waveforms.
9. Record the observations and results.

Example command:

```bash
ngspice filename.spice
```

---

## 11. Learning Outcomes

After completing Day 1, I gained knowledge of:

- NMOS transistor fundamentals.
- MOSFET terminal structure and operation.
- Threshold voltage and channel formation.
- Drain current versus drain-to-source voltage characteristics.
- NMOS cut-off, resistive and saturation regions.
- SPICE netlist creation and execution.
- DC sweep analysis using Ngspice.
- Sky130 PDK transistor model usage.
- Simulation waveform interpretation.

---

## 12. Applications

Understanding NMOS transistor characteristics is important for:

- CMOS inverter design.
- Digital logic circuit design.
- Analog amplifier design.
- Semiconductor device analysis.
- Integrated circuit development.
- Transistor-level circuit simulation.

---

## 13. Repository Structure

```text
NgspiceSky130-Day1/
│
├── README.md
│
├── Day1/
│   ├── D1SK1_Circuit_Design_and_SPICE/
│   ├── D1SK2_NMOS_Id_Vds/
│   ├── D1SK3_NMOS_Operating_Regions/
│   └── D1SK4_Introduction_to_SPICE/
│
├── simulation_results/
│   ├── Id_Vds/
│   └── NMOS_Regions/
│
└── screenshots/
    ├── ngspice_terminal.png
    ├── nmos_id_vds.png
    └── nmos_regions.png
```

*The folder names and screenshot names above are suggested. Update them to match your actual uploaded files.*

---

## 14. Conclusion

Day 1 provided a practical introduction to NMOS transistor characteristics and SPICE-based circuit simulation.

Through these exercises, I learned how an NMOS transistor operates under different bias conditions, how drain current varies with drain-to-source voltage, and how the transistor transitions between resistive and saturation regions.

I also gained hands-on experience with Ngspice, SPICE netlists and the Sky130 PDK.

This knowledge builds a strong foundation for further learning in CMOS circuit design, transistor-level analysis and VLSI design.

---

**Technologies:** Ngspice | Sky130 PDK | SPICE | Ubuntu | CMOS Design

**Learning Focus:** NMOS Characterization | DC Analysis | Circuit Simulation | MOSFET Operating Regions
