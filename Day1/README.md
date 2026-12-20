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
| SPICE | Circuit description and simulation language |
| Terminal | Executing simulation commands |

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

<img width="1536" height="339" alt="image" src="https://github.com/user-attachments/assets/f2d9df1a-25c0-487e-980f-9a258f02717b" />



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

<img width="1536" height="333" alt="image" src="https://github.com/user-attachments/assets/c81f1258-c775-479f-af1e-e39d191b5fcb" />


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

<img width="1536" height="339" alt="image" src="https://github.com/user-attachments/assets/9db27a95-adac-4067-98f8-d5a0d6d643f3" />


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

SPICE is used to simulate electronic circuits and analyse their electrical behaviour before implementing them in hardware.

A circuit diagram alone is not sufficient for SPICE simulation. It requires a textual description of the circuit called a **Netlist**, along with the necessary semiconductor device models.

The netlist describes:

- Circuit connections.
- Component values.
- Transistor dimensions.
- Voltage and current sources.
- Circuit analysis commands.

The MOSFET model parameters describe the electrical characteristics of the transistor.

Using these inputs, SPICE performs circuit simulation and generates results such as voltage and current waveforms.

---

## 7. SPICE Netlist

A SPICE netlist is a text-based representation of an electronic circuit.

It defines the components, their connections, component values and device models required for simulation.

The following is a basic example of an NMOS transistor netlist structure:
<img width="1171" height="390" alt="image" src="https://github.com/user-attachments/assets/a48bfd43-e41b-4161-9213-31154715ab36" />


```spice
* NMOS Circuit
.param VDD = 1.8

VGS gate 0 1.2
VDS drain 0 1.0

M1 drain gate 0 0 nmos_model W=1u L=0.15u

.end
```

**Note:** This is an illustrative netlist structure. The transistor model `nmos_model` must be defined or included before running the simulation.

### Explanation of Netlist Components

| Component | Description |
|---|---|
| M1 | NMOS transistor instance |
| VGS | Gate-to-source voltage source |
| VDS | Drain-to-source voltage source |
| drain | Drain terminal node |
| gate | Gate terminal node |
| 0 | Ground reference |
| W | Transistor channel width |
| L | Transistor channel length |
| nmos_model | NMOS device model |

### MOSFET Terminal Order in SPICE

The MOSFET terminal order in a SPICE netlist is:

```text
Mname Drain Gate Source Body Model
```

---

## 8. MOSFET Model Parameters

SPICE requires MOSFET model parameters to represent the electrical characteristics and behaviour of the transistor.

These parameters help the simulator calculate drain current, threshold voltage and other transistor characteristics.

### Important MOSFET Parameters

| Parameter | Description |
|---|---|
| VTO | Zero-body-bias threshold voltage |
| KP | Transconductance parameter |
| K2 | Body-effect-related model parameter in applicable MOS models |
| LAMBDA | Channel-length modulation parameter |
| W | Transistor channel width |
| L | Transistor channel length |
| U0 | Low-field carrier mobility parameter in applicable models |

### Importance of MOSFET Model Parameters

- They determine the electrical behaviour of the transistor.
- They help calculate drain current.
- They influence switching and conduction characteristics.
- They help simulate transistor behaviour under different operating conditions.

The Sky130 PDK provides transistor models that can be included in Ngspice simulations.

### Sky130 NMOS Model Files

The model files are used to represent the electrical characteristics of NMOS devices under different process conditions.

**ScreenShot**

<img width="959" height="539" alt="cmosday1" src="https://github.com/user-attachments/assets/154059cf-3719-4606-8926-f0423191815f" />


---

## 9. PVT Corners

PVT stands for:

- **P – Process:** Manufacturing variations during semiconductor fabrication.
- **V – Voltage:** Variations in the supply voltage.
- **T – Temperature:** Variations in operating temperature.

PVT corners are used to analyse how transistor and circuit performance changes under different process, voltage and temperature conditions.

<img width="959" height="527" alt="cmosday1corners" src="https://github.com/user-attachments/assets/a8a27ea9-7b46-45e2-ac77-0745859db037" />


### Importance of PVT Analysis

- Helps understand manufacturing variations.
- Analyses transistor performance at different temperatures.
- Checks circuit behaviour under different supply voltages.
- Helps improve circuit reliability.
- Supports robust semiconductor circuit design.

---

## 10. NGSPICE Simulation and Waveform Analysis

**Ngspice** is an open-source SPICE simulator used to analyse electronic circuits.

It helps understand transistor-level circuit behaviour through different simulation analyses.

<img width="959" height="539" alt="cmosday1graph" src="https://github.com/user-attachments/assets/97505518-f51a-483f-bd0e-312726170813" />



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
