## 1. SPICE Simulation

In Day 1, we learned the fundamentals of SPICE simulation, MOSFET model parameters and transistor dimensions.

In Day 2, we continued the simulation experiments to understand the effect of transistor dimensions on drain current and the concept of Velocity Saturation.

## 1.1 Understanding Velocity Saturation

Velocity Saturation is an important phenomenon in MOSFET devices, especially in short-channel transistors.

When a voltage is applied between the drain and source terminals, an electric field is created across the channel.

Initially, as the electric field increases, the velocity of electrons also increases.

However, after reaching a particular electric field, the electron velocity approaches its maximum limit, known as Saturation Velocity.

Beyond this point, even if the electric field increases, the electron velocity does not increase significantly.

This phenomenon is known as Velocity Saturation.

## 1.2 Effect of Transistor Width and Length on Drain Current

The drain current of a MOSFET depends on its physical dimensions, particularly the channel width (W) and channel length (L).

To study this effect, we performed simulations using two NMOS transistors with different dimensions.

**Device 1:**
- Width (W) = 1.8 µm
- Length (L) = 1.2 µm
- Peak Drain Current ≈ 410 µA

**Device 2:**
- Width (W) = 0.375 µm
- Length (L) = 0.25 µm
- Peak Drain Current ≈ 210 µA

### Simulation Results Comparison

<img width="1917" height="890" alt="image" src="https://github.com/user-attachments/assets/feb1b99f-ec10-4a43-bb06-0db1e2d5b5ba" />


**Velocity Saturation Comparison**

### Observations

1. Initially, we simulated an NMOS transistor with W = 1.8 µm and L = 1.2 µm.
2. We observed the drain current response from the simulation.
3. Next, we changed the transistor dimensions to W = 0.375 µm and L = 0.25 µm.
4. We performed the simulation again using the modified dimensions.
5. We compared the drain current obtained from both simulations.

### Analysis of Drain Current Variation

The drain current depends on the Width-to-Length ratio (W/L) of the MOSFET.

When the transistor dimensions are reduced, the channel characteristics change.

In short-channel MOSFETs, Velocity Saturation limits the carrier velocity.

### Key Observation

Changing the transistor width and length affects the drain current. Velocity Saturation also plays an important role in determining the current characteristics of short-channel MOSFETs.

## 1.3 NMOS Drain Current vs Drain-to-Source Voltage (ID–VDS)

In this experiment, we analyzed how the drain current (ID) of an NMOS transistor changes with the drain-to-source voltage (VDS).

### Simulation Procedure

- Set a fixed gate-to-source voltage (VGS).
- Sweep the drain-to-source voltage (VDS) over the required range.
- Repeat the simulation for different VGS values.
- Observe the variation in drain current for each gate voltage.

### Operating Regions

The ID–VDS characteristics illustrate two important regions of MOSFET operation:

1. **Linear Region:** The drain current increases with the applied drain-to-source voltage.
2. **Saturation Region:** The drain current becomes nearly constant as VDS increases further, according to the ideal long-channel MOSFET model.

### Observation

As the gate-to-source voltage increases, the drain current also increases. This happens because a higher gate voltage strengthens the inversion channel, allowing more carriers to flow between the source and drain.

<img width="959" height="539" alt="cmosday2 1" src="https://github.com/user-attachments/assets/76522583-3eec-49e6-90f3-eee79a48eae5" />


## 1.4 NMOS Drain Current vs Gate-to-Source Voltage (ID–VGS)

In this experiment, we investigated the dependence of NMOS drain current (ID) on the applied gate-to-source voltage (VGS).

### Simulation Procedure

- Maintain a constant drain-to-source voltage (VDS).
- Sweep the gate-to-source voltage (VGS).
- Record the corresponding drain current at each voltage level.
- Plot the obtained values to study the ID–VGS relationship.

### Characteristics Analysis

The drain current behavior can be understood in two conditions:

1. **Below Threshold Voltage:** The transistor remains in the OFF or weak-inversion region, where the drain current is very small.
2. **Above Threshold Voltage:** An inversion channel develops, and the drain current increases with the applied gate voltage.

### Observation

The ID–VGS characteristic demonstrates how the gate voltage controls the conduction of an NMOS transistor.

This characteristic is also useful for identifying the threshold voltage at which the transistor begins to conduct significantly.


## 1.5 Extraction of NMOS Threshold Voltage (VTH)

Threshold voltage (VTH) is the minimum gate-to-source voltage required to establish a strong inversion channel in an NMOS transistor.

The threshold voltage is extracted using the simulated ID–VGS characteristic.

### Extraction Procedure

1. Open the simulated ID–VGS characteristic graph.
2. Locate the portion of the curve where the drain current starts increasing significantly.
3. Draw a tangent along the approximately linear portion of the curve.
4. Extend the tangent until it intersects the VGS axis.
5. Read the corresponding gate voltage to estimate the threshold voltage.

### Simulation Result

<img width="959" height="539" alt="cmosday2 2" src="https://github.com/user-attachments/assets/665f2b2f-3fe7-4558-9f5c-7805cdfd4ff8" />

### Observation

From the ID–VGS graph, the threshold voltage of the simulated NMOS transistor was estimated to be approximately **0.77 V**.

The extracted value depends on the selected transistor model and simulation conditions.

# 2. Analysis of Voltage Transfer Characteristics

A CMOS inverter is a basic digital circuit used to perform logical inversion. It converts a LOW input signal into a HIGH output signal and a HIGH input signal into a LOW output signal.

A CMOS inverter is formed using two complementary MOSFETs:

- **PMOS Transistor:** Connected between the positive supply (VDD) and the output node.
- **NMOS Transistor:** Connected between the output node and ground (VSS).
- **Input (VIN):** Commonly connected to the gates of both transistors.
- **Output (VOUT):** Obtained from the common connection of both drain terminals.

The main purpose of this circuit is to generate the inverted version of the applied input signal.

## 2.1 MOSFET Switching Behaviour

A MOSFET can operate as an electronic switch controlled by the voltage applied at its gate terminal.

Its switching condition depends on the gate-to-source voltage (VGS) and threshold voltage (VT).

### OFF State

When the gate-to-source voltage is below the threshold voltage:

```math
|V_{GS}| < |V_T|
```

- The MOSFET remains in the OFF state.
- The conducting channel is not sufficiently formed.
- Ideally, no significant drain current flows.
- The transistor behaves like an open switch.

**Image:**

[Insert MOSFET OFF State Image Here]

### ON State

When the gate-to-source voltage exceeds the threshold voltage:

```math
|V_{GS}| > |V_T|
```

- The MOSFET enters the ON state.
- A conducting channel is established.
- Current can flow between the drain and source terminals.
- The transistor behaves like a closed switch in the ideal switch model.

**Image:**

[Insert MOSFET ON State Image Here]

**Important Note:** A practical MOSFET does not behave as an ideal switch. It has finite ON resistance, and its drain current depends on the applied terminal voltages and operating region.

For an NMOS, the gate must be sufficiently positive relative to the source. For a PMOS, the gate must be sufficiently negative relative to the source.

## 2.2 CMOS Inverter Switching Operation

The CMOS inverter operates by controlling the ON and OFF states of its PMOS and NMOS transistors.

Depending on the applied input voltage, one transistor conducts while the other remains OFF.

### Condition 1: LOW Input (VIN = 0 V)

When the input voltage is LOW:

- The PMOS transistor turns ON.
- The NMOS transistor turns OFF.
- The output node is pulled towards VDD.
- The load capacitance (CL) gets charged.
- The output voltage approaches the supply voltage.

**Result:** VOUT = HIGH.

**Image:**

[Insert LOW Input CMOS Inverter Image Here]

### Condition 2: HIGH Input (VIN = VDD)

When the input voltage is HIGH:

- The PMOS transistor turns OFF.
- The NMOS transistor turns ON.
- The output node gets connected to ground through the NMOS.
- The load capacitance (CL) discharges.
- The output voltage approaches zero.

**Result:** VOUT = LOW.

**Image:**

[Insert HIGH Input CMOS Inverter Image Here]

### CMOS Inverter Truth Table

| Input (VIN) | PMOS State | NMOS State | Output (VOUT) |
|---|---|---|---|
| LOW (0 V) | ON | OFF | HIGH (VDD) |
| HIGH (VDD) | OFF | ON | LOW (0 V) |

**Key Observation:** The CMOS inverter generates the opposite logic level of the applied input. Its operation is achieved through complementary switching of PMOS and NMOS transistors.

## 2.3 Electrical Characteristics of NMOS and PMOS

Before analysing the complete voltage transfer characteristics, it is important to understand the electrical behaviour of the individual transistors.

The NMOS and PMOS devices have different voltage and current reference directions.

### NMOS Terminal Voltages

For the NMOS transistor, the gate-to-source and drain-to-source voltages are:

```math
V_{GSN}=V_{IN}-V_{SS}
```

```math
V_{DSN}=V_{OUT}-V_{SS}
```

### PMOS Terminal Voltages

For the PMOS transistor, the corresponding terminal voltages are:

```math
V_{GSP}=V_{IN}-V_{DD}
```

```math
V_{DSP}=V_{OUT}-V_{DD}
```

### Current Relationship

Since both transistors are connected at the common output node, their current reference directions are opposite.

```math
I_{DSP}=-I_{DSN}
```

This relationship represents the current balance at the inverter output under DC steady-state conditions.

## 2.4 NMOS Drain Current Characteristics

The NMOS output characteristics represent the relationship between drain current (IDSN) and drain-to-source voltage (VDSN).

The simulation is performed by varying the drain-to-source voltage for different fixed gate-to-source voltage values.

### Important Observations

1. At low VDSN values, the NMOS operates in the linear region.
2. As VDSN increases, the drain current also increases.
3. At higher VDSN values, the transistor enters the saturation region.
4. Increasing VGSN results in higher drain current.
5. The characteristics help identify the operating regions of the NMOS transistor.

**Simulation Graph:**

[Insert NMOS ID vs VDS Graph Here]

## 2.5 PMOS Drain Current Characteristics

The PMOS output characteristics describe how the drain current changes with the applied drain-to-source voltage for different gate-to-source voltage values.

Unlike the NMOS, the PMOS operates with negative gate-to-source and drain-to-source voltages under the selected voltage reference convention.

### Important Observations

1. The PMOS operates when its gate voltage is sufficiently lower than its source voltage.
2. Increasing the magnitude of the gate-to-source voltage increases the drain current magnitude.
3. The transistor exhibits linear and saturation operating regions.
4. The output characteristics help understand PMOS switching and current behaviour.

**Simulation Graph:**

[Insert PMOS ID vs VDS Graph Here]

## 2.6 Combined NMOS and PMOS Characteristics

The combined characteristics help us understand how the NMOS and PMOS transistors interact inside a CMOS inverter.

Both devices contribute to controlling the output voltage based on the applied input voltage.

### Observations

1. The PMOS transistor provides the pull-up path towards VDD.
2. The NMOS transistor provides the pull-down path towards VSS.
3. Their current characteristics determine the output operating point.
4. During the switching transition, both transistors may conduct simultaneously.
5. The interaction between the two devices determines the inverter's voltage transfer characteristics.

**Combined Characteristics Graph:**

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/fd3fbce7-a7b1-42f5-b176-38d69974ccc3" />


**Key Observation:** Studying the individual and combined transistor characteristics provides an understanding of CMOS inverter operation and forms the foundation for analysing its Voltage Transfer Characteristics (VTC).

## 2.4 Load-Line Analysis of CMOS Inverter

Load-line analysis is used to determine the DC operating point of a CMOS inverter by combining the output characteristics of NMOS and PMOS transistors.

Since both transistors are connected to the same output node, their operating conditions are related through a common output voltage.

For a particular input voltage (VIN), the corresponding transistor voltages are calculated as follows.

**NMOS Voltage Equations:**

```math
V_{GSN}=V_{IN}
```

```math
V_{DSN}=V_{OUT}
```

**PMOS Voltage Equations:**

```math
V_{GSP}=V_{IN}-V_{DD}
```

```math
V_{DSP}=V_{OUT}-V_{DD}
```

At the output node, the PMOS and NMOS currents must satisfy Kirchhoff's Current Law (KCL).

Under DC steady-state conditions, the current supplied by the PMOS is balanced by the current conducted through the NMOS.

To determine the operating point, the corresponding NMOS and PMOS output characteristics are plotted using the common input and output voltage references.

The point where the two characteristic curves intersect represents the DC operating condition of the inverter.

This procedure is repeated for multiple input voltage values to determine the corresponding output voltages.

**Input Voltage Values Used for Analysis:**

- VIN = 0 V
- VIN = 0.5 V
- VIN = 1 V
- VIN = 1.5 V
- VIN = 2 V

The obtained intersection points are used to construct the Voltage Transfer Characteristic curve.

## 2.5 Voltage Transfer Characteristic (VTC) Analysis

The Voltage Transfer Characteristic (VTC) describes the output response of a CMOS inverter for different applied input voltages.

It is obtained by plotting the output voltage (VOUT) on the Y-axis against the input voltage (VIN) on the X-axis.

Using the operating points obtained from load-line analysis, we can observe how the inverter transitions between its HIGH and LOW output states.

### Combined Load-Line and VTC Results

The following graph illustrates the NMOS and PMOS characteristic intersections along with the resulting inverter transfer curve.

**CMOS Inverter Voltage Transfer Characteristics**

[Insert CMOS Inverter VTC Graph Here]

### VTC Simulation Results

For the selected supply voltage of VDD = 2 V, the following operating points were analysed.

| **Input Voltage (VIN)** | **Output Voltage (VOUT)** | **PMOS Operating Region** | **NMOS Operating Region** |
|---|---|---|---|
| 0 V | 2 V | Linear | OFF |
| 0.5 V | 1.5–2 V | Linear | Saturation |
| 1 V | Approximately 1 V | Saturation | Saturation |
| 1.5 V | 0–0.5 V | Saturation | Linear |
| 2 V | 0 V | OFF | Linear |

### Operating Point Analysis

**1. Input Voltage: VIN = 0 V**

- The PMOS transistor conducts and establishes the pull-up path.
- The NMOS transistor remains in the OFF state.
- The output node is pulled towards the positive supply.
- The output voltage reaches approximately 2 V.

**2. Input Voltage: VIN = 0.5 V**

- The PMOS transistor operates in the linear region.
- The NMOS transistor operates in saturation.
- Both transistor characteristics contribute to determining the output voltage.
- The output remains relatively close to the HIGH voltage level.

**3. Input Voltage: VIN = 1 V**

- Both NMOS and PMOS transistors operate in the saturation region.
- The inverter approaches its switching transition.
- The output voltage is approximately 1 V.

**4. Input Voltage: VIN = 1.5 V**

- The PMOS transistor operates in saturation.
- The NMOS transistor operates in the linear region.
- The pull-down action of the NMOS becomes dominant.
- The output voltage moves towards the LOW level.

**5. Input Voltage: VIN = 2 V**

- The PMOS transistor turns OFF.
- The NMOS transistor conducts strongly.
- The output node is pulled towards ground.
- The output voltage approaches 0 V.

### Key Observations

1. At lower input voltages, the output remains close to the supply voltage.
2. As the input voltage increases, the output voltage starts decreasing.
3. Around the switching region, the output voltage changes rapidly.
4. At higher input voltages, the output approaches ground potential.
5. The intersection of NMOS and PMOS characteristics determines the inverter's DC operating point.

**Key Takeaway:** Load-line analysis provides the operating points required to construct the CMOS inverter VTC and understand its voltage switching behaviour.

---

# 3. Conclusion

In this experiment, we investigated the electrical behaviour of MOSFETs and the switching characteristics of a CMOS inverter through SPICE simulations.

Initially, we examined how transistor width and length influence drain current and studied the effect of velocity saturation in short-channel devices.

We further analysed the NMOS and PMOS current-voltage characteristics and explored their different operating regions.

The CMOS inverter operation was studied by examining the complementary switching behaviour of the two transistors under different input conditions.

Finally, load-line analysis was performed to identify the DC operating points of the inverter. These points were used to construct and analyse the Voltage Transfer Characteristic (VTC).

**Day 2 Outcome:** Gained an understanding of MOSFET dimension effects, velocity saturation, NMOS and PMOS characteristics, CMOS inverter switching, load-line analysis and Voltage Transfer Characteristics.

