# Day 4 – CMOS Noise Margin Robustness Evaluation

## Overview

In this experiment, we studied the static behavior and noise margin characteristics of a CMOS inverter using **Ngspice and the Sky130 PDK**.

Noise margin is an important parameter in digital circuit design. It determines how much unwanted noise voltage a digital circuit can tolerate without affecting the correct interpretation of logic HIGH and logic LOW levels.

The main objective of this experiment is to understand CMOS inverter noise margins, calculate noise margin voltage parameters, and analyse how PMOS transistor width affects the noise margin.

## Index

1. [Introduction to Noise Margins](#1-introduction-to-noise-margins)
2. [Noise Margin Voltage Parameters](#2-noise-margin-voltage-parameters)
3. [Noise Margin Equations and Summary](#3-noise-margin-equations-and-summary)
4. [Noise Margin Variation with Respect to PMOS Width](#4-noise-margin-variation-with-respect-to-pmos-width)
5. [Sky130 Noise Margin Analysis](#5-sky130-noise-margin-analysis)

---

## 1. Introduction to Noise Margins

Noise margin is the maximum unwanted voltage disturbance that a digital circuit can tolerate while maintaining reliable logic operation.

In a CMOS inverter, the output voltage changes according to the applied input voltage.

- When the input is LOW, the output is HIGH.
- When the input is HIGH, the output is LOW.

The Voltage Transfer Characteristic (VTC) curve of a CMOS inverter is used to determine its noise margins.

Noise margins help us understand the reliability and robustness of a digital circuit when noise is present at its input.

**Key Points:**
- Noise margin indicates the noise tolerance of a digital circuit.
- Higher noise margins provide better immunity against unwanted voltage variations.
- Both NMH and NML are important for reliable digital circuit operation.

## 2. Noise Margin Voltage Parameters

To calculate the noise margins of a CMOS inverter, four important voltage parameters are identified from its Voltage Transfer Characteristic (VTC).

**1. VOH (Output High Voltage)**

The minimum guaranteed output voltage when the inverter produces a logic HIGH level.

**2. VOL (Output Low Voltage)**

The maximum guaranteed output voltage when the inverter produces a logic LOW level.

**3. VIH (Input High Voltage)**

The minimum input voltage recognized as a valid logic HIGH.

**4. VIL (Input Low Voltage)**

The maximum input voltage recognized as a valid logic LOW.

These voltage parameters are obtained from the VTC curve.

The points VIL and VIH are identified where the slope of the VTC curve is equal to -1.

## 2.1 Logic Voltage Levels

The four important voltage parameters used to describe CMOS logic levels are:

| Parameter | Description |
|---|---|
| $V_{IL}$ | Maximum input voltage recognised as LOW |
| $V_{IH}$ | Minimum input voltage recognised as HIGH |
| $V_{OL}$ | Maximum output voltage recognised as LOW |
| $V_{OH}$ | Minimum output voltage recognised as HIGH |

The input voltage regions are:

**Logic LOW:**

$$
V_{in}\leq V_{IL}
$$

**Undefined Region:**

$$
V_{IL}<V_{in}<V_{IH}
$$

**Logic HIGH:**

$$
V_{in}\geq V_{IH}
$$

The undefined region is the transition range in which the input cannot be guaranteed to represent a valid LOW or HIGH logic level.


**Image:**

<img width="605" height="279" alt="image" src="https://github.com/user-attachments/assets/318cb1f1-ef36-4931-9404-970bf70d4812" />


## 3. Noise Margin Equations and Summary

Noise margins are calculated using the four voltage parameters obtained from the CMOS inverter VTC curve.

**1. Noise Margin High (NMH)**

NMH represents the maximum noise voltage that can be tolerated at the HIGH logic level.

\[
NMH = V_{OH} - V_{IH}
\]

**2. Noise Margin Low (NML)**

NML represents the maximum noise voltage that can be tolerated at the LOW logic level.

\[
NML = V_{IL} - V_{OL}
\]

**Summary:**

- NMH determines the noise tolerance of the HIGH logic level.
- NML determines the noise tolerance of the LOW logic level.
- Higher noise margins indicate better noise immunity.
- A well-designed CMOS inverter should provide sufficient noise margins for reliable operation.

## 4. Noise Margin Variation with Respect to PMOS Width

The PMOS transistor width plays an important role in determining the switching characteristics of a CMOS inverter.

To study its effect, the PMOS width is varied while observing the corresponding changes in the Voltage Transfer Characteristic (VTC) curve and noise margin values.

When the PMOS width changes, its drive strength also changes. This affects the balance between NMOS and PMOS transistor strengths.

As a result, the switching threshold and voltage transfer characteristics of the inverter may change.

**Parameters Observed:**
- PMOS transistor width (Wp).
- Voltage Transfer Characteristic (VTC).
- Switching threshold voltage.
- Noise Margin High (NMH).
- Noise Margin Low (NML).

This analysis helps us understand how transistor sizing influences the noise immunity and robustness of a CMOS inverter.

###  Theoretical Comparison

The following table illustrates the effect of different PMOS-to-NMOS transistor sizing ratios on the noise margins and switching threshold of a CMOS inverter.

**Reference:** Theoretical example using TSMC 0.25 µm technology. These values are for theoretical comparison and are not measured SKY130 simulation results.

| **Sizing Ratio** | **NMH (V)** | **NML (V)** | **VM (V)** |
|---|---|---|---|
| 1× | 0.30 | 0.30 | 0.99 |
| 2× | 0.35 | 0.30 | 1.20 |
| 3× | 0.40 | 0.30 | 1.25 |
| 4× | 0.42 | 0.27 | 1.30 |
| 5× | 0.42 | 0.27 | 1.44 |

**Observations:**

- As the PMOS sizing ratio increases, the switching threshold ($V_M$) generally increases.
- The HIGH noise margin ($NM_H$) increases with PMOS sizing.
- The LOW noise margin ($NM_L$) remains nearly constant initially and decreases at higher sizing ratios.
- Transistor sizing affects the switching behaviour and noise immunity of the CMOS inverter.

The comparison demonstrates that the relative sizing of PMOS and NMOS transistors plays an important role in determining the switching threshold and noise margins of a CMOS inverter.

## 5. Sky130 Noise Margin Analysis

In this section, we perform noise margin analysis using the **Sky130 Process Design Kit (PDK)** with Ngspice.

The Sky130 transistor models are used to simulate the CMOS inverter and obtain its Voltage Transfer Characteristic.

The simulation results are used to identify the voltage parameters and evaluate the noise margins of the inverter.

**Analysis includes:**
- CMOS inverter simulation using Sky130 transistor models.
- Obtaining the Voltage Transfer Characteristic (VTC).
- Identifying VOH, VOL, VIH and VIL.
- Calculating NMH and NML.
- Evaluating the noise margin characteristics of the Sky130 CMOS inverter.

## 8. Practical Experiment – SKY130 and NGSpice

### 8.1 Simulation Setup

The CMOS inverter was simulated using the SkyWater SKY130 PDK to analyse its static behaviour and Voltage Transfer Characteristics (VTC).

The simulation parameters are listed below:

| **Parameter** | **Value** |
|---|---|
| Technology | SKY130 |
| Simulator | NGSpice |
| Process Corner | TT |
| Supply Voltage | 1.8 V |
| PMOS Model | `pfet_01v8` |
| NMOS Model | `nfet_01v8` |
| PMOS Width | 1 µm |
| NMOS Width | 0.36 µm |
| Channel Length | 0.15 µm |
| Load Capacitance | 50 fF |

### 8.2 Navigate to the Design Directory

To perform the simulation, navigate to the SKY130 circuit design workshop directory.

```bash
cd ~/sky130CircuitDesignWorkshop
cd design
ls
```

### 8.3 DC Sweep Analysis

A DC sweep analysis was performed to study the relationship between the input voltage and output voltage of the CMOS inverter.

The input voltage was varied from 0 V to 1.8 V with a step size of 0.01 V.

The following DC sweep command was used:

```spice
.dc Vin 0 1.8 0.01
```

### 8.4 Run the Simulation

The following NGSpice netlist was used for the CMOS inverter noise margin analysis.

**Netlist File:**

`day4_inv_noise_margin_wp1_wn036.spice`

**Execute the Simulation:**

```bash
ngspice day4_inv_noise_margin_wp1_wn036.spice
```

After entering the NGSpice terminal, execute the following commands:

```spice
run
plot v(out) vs v(in)
```

These commands execute the DC sweep analysis and generate the Voltage Transfer Characteristic plot.

---

## 9. Simulation Results

### 9.1 Voltage Transfer Characteristics (VTC)

The Voltage Transfer Characteristic (VTC) plot represents the relationship between the input voltage ($V_{in}$) and output voltage ($V_{out}$) of the CMOS inverter.

**Observations:**

- At low input voltage, the PMOS transistor remains ON and the output voltage stays HIGH.
- As the input voltage increases, the NMOS transistor starts conducting and the output voltage decreases.
- The transition occurs approximately between 0.85 V and 0.90 V.
- At high input voltage, the NMOS transistor remains ON and the output voltage approaches LOW.

**CMOS Inverter Voltage Transfer Characteristics**

<img width="959" height="527" alt="cmosday4-1" src="https://github.com/user-attachments/assets/0f5d4347-0315-4737-b3ef-8a2ec3c77aeb" />


## Conclusion

In this experiment, we studied the noise margin characteristics of a CMOS inverter using Ngspice and the Sky130 PDK.

We understood the four important voltage parameters (VOH, VOL, VIH and VIL) and calculated the Noise Margin High (NMH) and Noise Margin Low (NML).

We also analysed how variations in PMOS transistor width influence the Voltage Transfer Characteristic and noise margin of a CMOS inverter.

This experiment helped us understand the importance of noise margin in designing robust and reliable CMOS digital circuits.
