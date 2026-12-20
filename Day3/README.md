# Day 3 – CMOS Switching Threshold and Dynamic Simulations Using Ngspice

## Introduction

Day 3 focuses on understanding the static and dynamic behaviour of CMOS inverters using Ngspice and the Sky130 Process Design Kit (PDK).

A CMOS inverter is one of the fundamental building blocks of digital integrated circuits. It consists of two complementary MOS transistors: an NMOS transistor and a PMOS transistor.

The main objective of this day is to understand how a CMOS inverter switches between logic HIGH and logic LOW states, how its switching threshold is determined, and how transistor sizing affects its performance.

In this session, we explored SPICE deck creation, Voltage Transfer Characteristics (VTC), switching threshold analysis, and transient simulations. We also investigated the impact of increasing PMOS width on the static and dynamic performance of a CMOS inverter.

## Index

1. [Voltage Transfer Characteristics – SPICE Simulations](#1-voltage-transfer-characteristics--spice-simulations)
   - 1.1 SPICE Deck Creation for CMOS Inverter
   - 1.2 SPICE Simulation for CMOS Inverter
   - 1.3 Sky130 SPICE Simulation for CMOS

2. [Static Behavior Evaluation – CMOS Inverter Robustness – Switching Threshold](#2-static-behavior-evaluation--cmos-inverter-robustness--switching-threshold)
   - 2.1 Switching Threshold (Vm)
   - 2.2 Analytical Expression of Vm as a Function of (W/L)p and (W/L)n
   - 2.3 Analytical Expression of (W/L)p and (W/L)n as a Function of Vm
   - 2.4 Static and Dynamic Simulation of CMOS Inverters
   - 2.5 Static and Dynamic Simulation of CMOS Inverter with Increased PMOS Width
   - 2.6 Applications

---

# 1. Voltage Transfer Characteristics – SPICE Simulations

## 1.1 SPICE Deck Creation for CMOS Inverter

SPICE stands for Simulation Program with Integrated Circuit Emphasis. It is widely used to simulate electronic circuits and analyse their electrical characteristics before physical implementation.

In this experiment, we created a SPICE deck (netlist) to simulate a CMOS inverter using NMOS and PMOS transistors.

A CMOS inverter consists of:
- One PMOS transistor connected to the supply voltage (VDD).
- One NMOS transistor connected to ground (GND).
- Both transistor gates connected together to form the input.
- Both transistor drains connected together to form the output.

### Working Principle

The CMOS inverter operates based on the complementary switching behaviour of NMOS and PMOS transistors.

**Case 1: Input LOW (VIN = 0 V)**

- PMOS transistor turns ON.
- NMOS transistor turns OFF.
- Output is pulled towards VDD.
- Therefore, the output logic is HIGH.

**Case 2: Input HIGH (VIN = VDD)**

- PMOS transistor turns OFF.
- NMOS transistor turns ON.
- Output is pulled towards ground.
- Therefore, the output logic is LOW.

### SPICE Deck Parameters

The following parameters are considered while creating the SPICE netlist:

- Supply voltage (VDD).
- Input voltage source (VIN).
- NMOS transistor dimensions (W/L).
- PMOS transistor dimensions (W/L).
- Sky130 transistor model files.
- Simulation commands and analysis settings.

The SPICE netlist provides all the necessary circuit information for Ngspice to perform the simulation.

**Image:** Add the CMOS inverter circuit diagram or SPICE netlist screenshot here.

<img width="364" height="549" alt="image" src="https://github.com/user-attachments/assets/62efc588-6740-422d-b5ab-f4e9a0f36054" />


## 1.2 SPICE Simulation for CMOS Inverter

After creating the SPICE deck, we performed simulations using Ngspice to analyse the Voltage Transfer Characteristics of the CMOS inverter.

The Voltage Transfer Characteristic represents the relationship between the input voltage (VIN) and output voltage (VOUT).

For this simulation:
- The input voltage is varied from 0 V to VDD.
- The output voltage is measured for different input voltage levels.
- The input and output voltage relationship is plotted.
- The switching behaviour of the CMOS inverter is analysed.

### Operating Regions of CMOS Inverter

The Voltage Transfer Characteristics can be divided into different operating regions.

**Region 1 – Cut-off Region**

When the input voltage is LOW, the PMOS transistor conducts while the NMOS transistor remains OFF. The output voltage stays close to VDD.

**Region 2 – Transition Region**

As the input voltage increases, the NMOS transistor starts conducting more strongly, while the PMOS transistor gradually loses conduction.

Both transistors conduct during the transition, causing the output voltage to decrease rapidly.

**Region 3 – Pull-down Region**

When the input voltage becomes HIGH, the NMOS transistor conducts strongly and pulls the output towards ground. The PMOS transistor becomes OFF.

### Important Parameters Observed

- Input voltage (VIN).
- Output voltage (VOUT).
- Switching threshold voltage.
- Transition region.
- Logic HIGH and logic LOW levels.

The VTC curve helps us understand the voltage switching behaviour and the operating characteristics of the CMOS inverter.

**Simulation Result:**

Add the Ngspice VTC waveform screenshot here.

<img width="959" height="539" alt="cmosday3" src="https://github.com/user-attachments/assets/fa87ef01-71f3-4c2b-a083-98510bf24ee5" />


## 1.3 Sky130 SPICE Simulation for CMOS

In this experiment, we performed CMOS inverter simulations using the Sky130 Process Design Kit.

The Sky130 PDK provides transistor models and technology-specific parameters required for accurate circuit-level simulations.

Instead of using only ideal MOSFET models, we used Sky130 device models to study the practical electrical behaviour of NMOS and PMOS transistors.

### Simulation Procedure

1. Identified the required Sky130 NMOS and PMOS model files.
2. Included the transistor models in the SPICE netlist.
3. Defined the CMOS inverter circuit connections.
4. Applied the required supply voltage.
5. Configured the DC sweep analysis.
6. Executed the simulation using Ngspice.
7. Observed the resulting input and output voltage characteristics.

### Key Observations

- The output voltage remains HIGH when the input is LOW.
- The output voltage becomes LOW when the input is HIGH.
- A transition region exists between the two logic states.
- The transistor models influence the switching characteristics.
- The VTC curve provides information about inverter performance.

**Image:** Add the Sky130 CMOS inverter simulation results here.

<img width="959" height="539" alt="cmosday3 1" src="https://github.com/user-attachments/assets/2dbab880-b74b-4dbd-896e-d32efded9e34" />


---

# 2. Static Behavior Evaluation – CMOS Inverter Robustness – Switching Threshold

## 2.1 Switching Threshold (Vm)

The switching threshold (Vm) is an important parameter used to evaluate the static behaviour of a CMOS inverter.

It is defined as the input voltage at which the output voltage becomes equal to the input voltage.

At the switching threshold:

\[
V_{IN}=V_{OUT}=V_m
\]

At this operating point, both NMOS and PMOS transistors conduct.

The switching threshold determines the point at which the inverter changes its output logic state.

### Importance of Switching Threshold

- Determines the switching point of the inverter.
- Influences the noise margin of the circuit.
- Helps evaluate logic-level robustness.
- Depends on NMOS and PMOS transistor sizing.
- Plays an important role in CMOS circuit design.

### Switching Threshold on VTC Curve

The switching threshold can be identified from the intersection of the Voltage Transfer Characteristic curve and the line:

\[
V_{OUT}=V_{IN}
\]

The intersection point represents Vm.

**Image:** Add the VTC curve showing the switching threshold Vm here.

## 2.2 Analytical Expression of Vm as a Function of (W/L)p and (W/L)n

In this section, we studied the mathematical relationship between the switching threshold voltage and the transistor sizing ratios.

The switching threshold depends on the relative driving strengths of NMOS and PMOS transistors.

The drain current of a MOSFET in the saturation region can be approximately represented by:

$$
I_D = \frac{1}{2}\mu C_{ox}\left(\frac{W}{L}\right)(V_{GS}-V_T)^2
$$

Where:

- \(I_D\) = Drain current.
- \(\mu\) = Carrier mobility.
- \(C_{ox}\) = Gate oxide capacitance per unit area.
- \(W\) = Channel width.
- \(L\) = Channel length.
- \(V_{GS}\) = Gate-to-source voltage.
- \(V_T\) = Threshold voltage.

At the switching threshold, the magnitudes of NMOS and PMOS drain currents are approximately equal.

$$
I_{Dn} = |I_{Dp}|
$$

Using the long-channel square-law model, the switching threshold can be expressed as:

$$
V_m =
\frac{
\sqrt{\beta_p}(V_{DD}-|V_{Tp}|)
+\sqrt{\beta_n}V_{Tn}
}{
\sqrt{\beta_n}+\sqrt{\beta_p}
}
$$

Where:

\[
\beta_n=\mu_n C_{ox}(W/L)_n
\]

\[
\beta_p=\mu_p C_{ox}(W/L)_p
\]

This equation shows that the switching threshold depends on the relative strengths of the NMOS and PMOS transistors.

**Important:** These are ideal long-channel analytical expressions. Actual Sky130 simulation results may differ because of short-channel effects and technology-specific device models.

### Key Understanding

- Increasing NMOS strength generally shifts the switching threshold towards a lower voltage.
- Increasing PMOS strength generally shifts the switching threshold towards a higher voltage.
- Proper transistor sizing helps achieve the required switching threshold.

## 2.3 Analytical Expression of (W/L)p and (W/L)n as a Function of Vm

In this section, we studied how to calculate the required PMOS and NMOS transistor sizing ratios for a desired switching threshold voltage (Vm).

At the switching threshold, the NMOS and PMOS drain currents are equal in magnitude.

**Step 1: Current Equality**

$$
I_{Dn}=|I_{Dp}|
$$

**Step 2: Apply the Square-Law Current Equations**

$$
\frac{1}{2}\beta_n(V_m-V_{Tn})^2
=
\frac{1}{2}\beta_p(V_{DD}-V_m-|V_{Tp}|)^2
$$

### Step 3: Apply the Current Equality Condition

At the switching threshold (\(V_m\)), both NMOS and PMOS transistors operate in the saturation region.

Therefore, the drain currents of NMOS and PMOS are equal in magnitude.

\[
I_{Dn}=|I_{Dp}|
\]

Substituting the MOSFET saturation current equations:

\[
\frac{1}{2}\beta_n(V_m-V_{Tn})^2
=
\frac{1}{2}\beta_p(V_{DD}-V_m-|V_{Tp}|)^2
\]

### Step 4: Simplify the Equation

Cancelling the common factor \(1/2\):

\[
\beta_n(V_m-V_{Tn})^2
=
\beta_p(V_{DD}-V_m-|V_{Tp}|)^2
\]

Rearranging:

\[
\boxed{
\frac{\beta_p}{\beta_n}
=
\left(
\frac{V_m-V_{Tn}}
{V_{DD}-V_m-|V_{Tp}|}
\right)^2
}
\]

### Step 5: Substitute the Transistor Strength Equations

The transistor strength factor (\(\beta\)) depends on carrier mobility, oxide capacitance, and transistor dimensions.

**For NMOS:**

\[
\beta_n=\mu_n C_{ox}\left(\frac{W}{L}\right)_n
\]

**For PMOS:**

\[
\beta_p=\mu_p C_{ox}\left(\frac{W}{L}\right)_p
\]

Where:

- \(\mu_n\) = Electron mobility
- \(\mu_p\) = Hole mobility
- \(C_{ox}\) = Gate oxide capacitance per unit area
- \(W\) = Channel width
- \(L\) = Channel length

Substituting these expressions into the previous equation:

\[
\boxed{
\frac{
\mu_p C_{ox}(W/L)_p
}{
\mu_n C_{ox}(W/L)_n
}
=
\left(
\frac{V_m-V_{Tn}}
{V_{DD}-V_m-|V_{Tp}|}
\right)^2
}
\]

This equation shows that the switching threshold depends on the relative strength of NMOS and PMOS transistors.

**Key Observation:**

The PMOS-to-NMOS sizing ratio determines the relative driving strengths of the two transistors. By adjusting their dimensions, we can control the switching threshold of a CMOS inverter.

*Note: The above derivation is based on the ideal long-channel MOSFET square-law model.*

## 2.4 Static and Dynamic Simulation of CMOS Inverters

In this experiment, we studied the static and dynamic characteristics of CMOS inverters using Ngspice.

Both analyses are important because a CMOS inverter must provide correct logic levels and respond properly to changing input signals.

### A. Static Simulation (DC Analysis)

Static simulation is used to analyse the DC behaviour of the CMOS inverter.

In this analysis, the input voltage is gradually varied from 0 V to VDD, and the corresponding output voltage is measured.

**Simulation Steps:**

1. Created the CMOS inverter SPICE netlist.
2. Included the required Sky130 transistor models.
3. Applied the DC input voltage sweep.
4. Executed the simulation using Ngspice.
5. Plotted the Voltage Transfer Characteristics.
6. Identified the switching threshold voltage.

**Parameters Analysed:**

- Input voltage (VIN).
- Output voltage (VOUT).
- Switching threshold (Vm).
- Voltage transfer characteristics.
- Logic HIGH and LOW levels.

### B. Dynamic Simulation (Transient Analysis)

Dynamic simulation is used to analyse the time-dependent behaviour of a CMOS inverter.

In this analysis, a pulse input signal is applied to the inverter, and the output response is observed over time.

The input signal continuously changes between LOW and HIGH voltage levels.

**Simulation Steps:**

1. Created a pulse input voltage source.
2. Configured the transient simulation parameters.
3. Applied the input pulse to the CMOS inverter.
4. Executed transient analysis using Ngspice.
5. Observed the input and output waveforms.
6. Analysed the inverter switching response.

### Important Dynamic Parameters

**1. Rise Time**

The time taken by the output voltage to rise from approximately 10% to 90% of its final value.

**2. Fall Time**

The time taken by the output voltage to fall from approximately 90% to 10% of its initial value.

**3. Propagation Delay**

Propagation delay represents the time difference between an input transition and the corresponding output transition.

It is generally measured using the 50% voltage points.

- \(t_{pHL}\): Delay when the output changes from HIGH to LOW.
- \(t_{pLH}\): Delay when the output changes from LOW to HIGH.

The average propagation delay is:

\[
t_p=\frac{t_{pHL}+t_{pLH}}{2}
\]

### Static vs Dynamic Analysis

| Static Analysis | Dynamic Analysis |
|---|---|
| Uses DC sweep | Uses transient analysis |
| Studies voltage characteristics | Studies time-dependent behaviour |
| Determines switching threshold | Determines switching response |
| Produces VTC curve | Produces input and output waveforms |
| Analyses logic levels | Analyses delay and rise/fall times |

**Simulation Results:**

Add the DC and transient simulation waveforms here.

## 2.5 Static and Dynamic Simulation of CMOS Inverter with Increased PMOS Width

In this experiment, we increased the PMOS transistor width and studied how the change affects the static and dynamic characteristics of a CMOS inverter.

The width of a MOSFET directly influences its current-driving capability.

For a fixed channel length, increasing the transistor width increases its width-to-length ratio (W/L).

This generally increases the transistor's driving strength.

### Effect of Increasing PMOS Width

When the PMOS width is increased:

- PMOS driving strength increases.
- Pull-up capability becomes stronger.
- The switching threshold generally shifts towards a higher voltage.
- The VTC characteristics change.
- Output rise and fall behaviour may change.
- Input and internal capacitances may increase.

### A. Static Simulation

We performed DC analysis to compare the Voltage Transfer Characteristics before and after increasing PMOS width.

The main objective was to observe the change in switching threshold.

**Parameters Observed:**

- Input voltage (VIN).
- Output voltage (VOUT).
- Switching threshold (Vm).
- Transition region.
- Changes in the VTC curve.

### B. Dynamic Simulation

We performed transient analysis using a pulse input signal.

The input and output waveforms were observed to understand how increasing PMOS width affects the switching response.

**Parameters Observed:**

- Output rise time.
- Output fall time.
- Propagation delay.
- Pull-up and pull-down response.
- Overall switching behaviour.

### Comparison

| Parameter | Original PMOS Width | Increased PMOS Width |
|---|---|---|
| PMOS driving strength | Lower | Higher |
| Pull-up capability | Lower | Higher |
| Switching threshold | Reference value | Generally increases |
| Output rise behaviour | Reference response | May improve |
| Output fall behaviour | Reference response | May change |

The exact changes in delay and waveform shape depend on the transistor models, load capacitance, and input conditions.

### Key Learning

This experiment demonstrates that transistor sizing plays an important role in determining the switching threshold and dynamic performance of a CMOS inverter.

By adjusting PMOS and NMOS dimensions, designers can control the balance between pull-up and pull-down strengths.

**Simulation Results:**

Add the original and increased-PMOS-width VTC and transient waveform screenshots here.

## 2.6 Applications

The study of CMOS inverter switching threshold and dynamic characteristics is important in modern VLSI circuit design.

The concepts learned in these experiments are used in several areas of semiconductor design.

### 1. Digital Logic Design

CMOS inverters are used as fundamental building blocks for implementing digital logic circuits.

### 2. CMOS Standard Cell Design

Transistor sizing and switching behaviour are important when developing standard cells for ASIC design.

### 3. Buffer Design

CMOS inverters are used as buffers to drive capacitive loads and improve signal driving capability.

### 4. High-Speed Circuit Design

Understanding propagation delay, rise time, and fall time helps designers optimise the speed of digital circuits.

### 5. Noise Margin Analysis

Switching threshold analysis helps evaluate the noise tolerance and reliability of digital logic circuits.

### 6. VLSI Power and Performance Optimisation

Proper transistor sizing helps designers balance switching speed, power consumption, and circuit area.

---
## 3. Static Behaviour Evaluation – CMOS Inverter Robustness

### 3.1 Switching Threshold (Vm)


<img width="662" height="308" alt="image" src="https://github.com/user-attachments/assets/5e757971-ee10-4a27-96d0-21432e19c4f9" />


The switching threshold (\(V_m\)) is the voltage at which the input voltage (\(V_{in}\)) is equal to the output voltage (\(V_{out}\)) of a CMOS inverter.

\[
V_{in}=V_{out}=V_m
\]

To study the effect of transistor sizing on the switching threshold, simulations were performed by varying the NMOS width while keeping the PMOS dimensions constant.

**Simulation Parameters:**

- NMOS Width (\(W_n\)) = 0.375 µm
- PMOS Width (\(W_p\)) = 0.375 µm (initial configuration)
- Channel Length (\(L_n=L_p\)) = 0.25 µm
- NMOS Width-to-Length Ratio (\(W_n/L_n\)) = 1.5
- PMOS Width-to-Length Ratio (\(W_p/L_p\)) = 1.5 (initial configuration)

### 3.2 Simulation Results

The following table shows the variation in rise delay, fall delay, and switching threshold for different NMOS width-to-length ratios.

| PMOS Ratio (\(W_p/L_p\)) | NMOS Ratio (\(W_n/L_n\)) | Rise Delay | Fall Delay | \(V_m\) |
|---|---:|---:|---:|---:|
| \(W_p/L_p\) | \(W_n/L_n\) | 148 ps | 71 ps | 0.99 V |
| \(W_p/L_p\) | \(2W_n/L_n\) | 80 ps | 76 ps | 1.2 V |
| \(W_p/L_p\) | \(3W_n/L_n\) | 57 ps | 80 ps | 1.25 V |
| \(W_p/L_p\) | \(4W_n/L_n\) | 45 ps | 84 ps | 1.35 V |
| \(W_p/L_p\) | \(5W_n/L_n\) | 37 ps | 88 ps | 1.4 V |

**Observation:**

- As the NMOS width increases, the rise delay decreases from 148 ps to 37 ps.
- The fall delay gradually increases from 71 ps to 88 ps.
- The switching threshold (\(V_m\)) increases from 0.99 V to 1.4 V.
- Changing the NMOS and PMOS strength ratio affects the switching point and timing characteristics of the CMOS inverter.

**Key Point:**

\(V_m\) represents the switching point of the CMOS inverter where the input and output voltages are equal.



# Conclusion

In Day 3, we explored the static and dynamic behaviour of CMOS inverters using Ngspice and the Sky130 PDK.

We started by creating SPICE decks and performing Voltage Transfer Characteristic simulations. We then studied the switching threshold (Vm) and its relationship with NMOS and PMOS transistor sizing.

We also performed DC and transient simulations to understand the inverter's voltage characteristics, propagation delay, rise time, and fall time.

Finally, we increased the PMOS transistor width and analysed its impact on the switching threshold and dynamic response.

Through these experiments, we gained a better understanding of CMOS inverter operation, transistor sizing, switching behaviour, and the importance of SPICE simulations in practical VLSI circuit design.
