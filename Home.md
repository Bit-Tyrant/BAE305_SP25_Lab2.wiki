# Lab 2 -- For Good Measure: Basic Circuits
***

By: Zachary Lloyd, Andrew Meade, and Z Uruakpa

## Summary
***
The goal of our work in this lab was to build and test two circuits to verify Kirchoof's Current and Volatge Laws (KVL and KCL) and Thevin/Norton's theory of superpositon. KCL states that all the currents going into and out of a junction in a circuit add to zero, and KVL, also called the looop rule, states that if you follow a complete loop in a circuit-either around the whole thing or just one section that forms a closed loop- the voltages will ultimately cancel out to zero. Thevenin's superposition theorem states that we can replace the many components of  a more complicated circuit with one equivalent voltage and resistance, found by removing the "load", and measuring the voltage drop that would exist across the load, to be called Vth. We can measure or add up the resistance of the entire circuit with voltage and current sources turned to zero to get the equivalent resistance, Rth.

We built two circuits, one of which had resistors in series which we soldered ourself, and a second circuit with parallel resitors we built on a breadboard. We tested our components, calculated expected values based on the laws described above, and began to verify our predictions. We recorded our results below, testing currents and voltages of our circuits at different points to test Kirchoff's laws. We also altered our second circuit to test Thevenin's theorems in ways we'll describe below. Our results confirmed our calculations, within the tolerances of our components, and we were able to successfully build and test both circuits.       
## Materials
***

•	A soldering station

•	A small piece of solder

•	Solder protoboard

•	Resistors: 1kΩ, 2.2 kΩ, 2.2 kΩ, 5.1 kΩ, 4.7 kΩ, 6.8 kΩ, 15 kΩ, 220 kΩ


## Assembly Procedures
***

### Initialization

![20250130_142322](https://github.com/user-attachments/assets/282d98ee-2e8b-4fca-bc6f-41f6b366006f)
*Image 1*. The initial setup of equipment used in this lab.


### Circuit 1

We set the temperature of the soldering iron to 700 &deg;C, tinned the soldering iron, and made contact of the soldering iron, the component to be soldered, and some solder. Below is a picture.


![20250130_144112](https://github.com/user-attachments/assets/f6cc3deb-4c1b-4d93-95c1-7d4314b15d8b)
*Image 2*. Front angle of Andrew soldering.


<p align="center">
    <img src=https://github.com/user-attachments/assets/71eb6b21-b053-4c99-84ff-2e4f2424f675>
</p;>

*Image 3*. Close-up view of solder protoboard and its completed circuit


### Circuit 2

As with the 1st circuit, the 2nd circuit was designed to match the circuit diagram provided in the Lab assignment.


![20250130_152656](https://github.com/user-attachments/assets/055f892d-8fcd-44d8-8500-21515264e7b4)
*Image 4*. Close-up, top view of the circuit.


## Test Equipment
***

1.) Fluke 87 V DMM

2.) Power Supply

## Test Procedure and Results
***
Test results were acquired using the following procedure:


### Circuit 1
The DC Power Supply in circuit 1 was set at 10VDC and connect it to the circuit, and its voltage drop across each resistor was measured using the fluke DMM

![20250130_150955](https://github.com/user-attachments/assets/5773d9e4-2833-40d2-bc65-100e2090a847)
*Image 5*. The setup for the circuit board's connection to a power source and the DMM.

### Test Results
***

### Setup
Resistors:
|Circuit/Resistor Label|Expected (k&Omega;)|Measured (k&Omega;)|
|-|-|-|
|C1/R<sub>1</sub>|1|.983|
|C2/R<sub>4</sub>|220|218.1|
|C2/R<sub>1</sub>|4.7|4.671|
|C2/R<sub>2</sub>|6.8|6.7|
|C2/R<sub>3</sub>|15|14.88|
|C1/R<sub>2</sub> and C2/R<sub>5</sub>|2.2|2.168|
|C1/R<sub>3</sub>|5.1|4.98|

*Table 1*. Provided resistors and their measured values, with 5% tolerance.

### Circuit 1
|Resistance (k&Omega;)|8.13|
|-|-|
|Voltage (V)|9.99|


|Label|Measured (V)|
|-|-|
|R<sub>1</sub>|1.209|
|R<sub>2</sub>|2.665|
|R<sub>3</sub>|6.118|

*Table 2*. Voltage drop across each resistor in the circuit.

|Calculated (mA)|Measured (mA)| 
|-|-|
|1.23|1.24|

### Circuit 2

For circuit 2, Resistor values were verified using the fluke DMM and the current through all the resistors was measured as well as the voltage drop across all the resistors. 
All values were recorded in tables, with table 1 being for currents and table 2 for voltage drop
|Voltage (V)|9.98|
|-|-|

|Label|Measured (mA)|
|-|-|
|I<sub>1</sub>|1.49|
|I<sub>2/3</sub>|0.4|
|I<sub>4</sub>|0.03|
|I<sub>5</sub>|1.2|

*Table 1*. Measured Currents on Circuit 2


VOLTAGE
|Label|Measured (V)|Calculated (V)|
|-|-|-|
|V<sub>1</sub>|7.04|7|
|V<sub>2</sub>|0.912|0.935|
|V<sub>3</sub>|2.026|2.174|
|V<sub>4</sub>|2.941|3|
|V<sub>5</sub>|2.941|3|

*Table 2*. Voltages Comparison

The team further went to uncover the circuits Thevenin-Northn Equivalents using the following procedure as quoted from the LAB2 - Basic circuits handout:

1.	Remove R5. The ending circuit should look as shown in Figure 3. Notice that I3 only goes through R4 now. It is no longer split with R5.
2.	Measure the voltage across R4, the same voltage that would be applied to the “load”. This is the same VTH.
3.	Use the DMM in DC current mode and connect it to the terminals of R4. This will act as a short circuit at the load terminals, allowing us to measure IN.
4.	Remove the DCPS leads from the circuit and replace them with one wire joining the disconnected end of R1 with the disconnected ends of R3 or R4.
5.	Use the DMM as an Ohm meter to measure the equivalent resistance (RTH/RN) for the whole passive circuit.

|Label|Measured|Calculated|
|-|-|-|
|V<sub>TH</sub> (V)|8.05|8.08|
|I<sub>N</sub> (mA)|2.12|2.1| 
|R<sub>TH</sub>/<sub>N</sub> (k&Omega;)|24.3|24.54|

*Table 3*. Thevenin-Norton Equivalents

## Discussion
***
Pertaining to Circuit 2...

The currents, as seen in *Table 1*, are at most 0.22mA different from the expected values according to Kirchhoff's Current Law. Based on KCL, the current going across R<sub>1</sub> (I<sub>1</sub>) and heading into the next node should be equal to the currents leaving the node (I<sub>2/3</sub>, I<sub>4</sub>, and I<sub>5</sub>), but they are different currents.

The voltages, as seen in *Table 2*, comply with Kirchhoff's Voltage Law. Based on KVL, the sum of all the voltages around any closed loop in a circuit is equal to zero.

|Total Power (W)|24|
|-|-|

|Label|Power Dissipated (W)|
|-|-|
|R<sub>1</sub>|6.96|
|R<sub>2</sub>|2.68|
|R<sub>3</sub>|5.952|
|R<sub>4</sub>|6.543|
|R<sub>5</sub>|2.6016|

*Table 4*. Power dissipated by each resistor, calculated.

We were able to find that our components dissipated all the power supplied by the voltage source.
We were also able to find that our calculated values for Thevenin/Norton equivalent resistances, voltages and current were consistent with what we expected to find,as shown in table 3. 
## Conclusion
***
In this lab, we wanted to verify some fundamental theorems of electrical engineering- Kirchoff's Voltage and Current Laws, and Thevenin/Norton's theory of superposition. Kirchoff's laws are a basic tool of circuit analysis used in Physics and Electrical Engineering to find unknown currents and voltages of circuit components. To test these laws, we created two circuits and measured these values to verify if they matched our calculations. We used this as an opportunity to learn soldering, as we soldered one of the circuits ourselves. It was also a chance to verify with instruments the kind of calculations we've been doing on paper in Physics 2 and EE 305. With this lab we were able to see that our values for Kirchoff's laws did match what we measured within the tolerance of our components. We were also able to alter our circuit, removing the load to test voltage across load and connecting both ends of the whole circuit with the voltage source off to find  equivalent resistance directly with the DMM. This was particularly instructive, as that aspect of Thevenin problems in the past had been purely theoretical. To be able to see that these "equivalent" values were actually directly measurable on a simple circuit was interesting. 

