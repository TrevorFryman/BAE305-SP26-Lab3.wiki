# Lab 3 - For Good Measure: Basic Circuits
* Trevor Fryman
* Cole Crumbaker

# Introduction
The goal of this lab is become familiar with basic circuits, measuring different properties of them, and soldering. In this lab, you will construct a series circuit, soldering parts of it together. From there, you will learn practical methods for measuring the voltage, current, and resistance of the circuit. Then, you will construct a parallel circuit and will use measurements from the circuit to verify KCL, KVL, Thevenin, and Norton formulas.

# Materials
Soldering material, Solder protoboard, and 8 Resistors

# Methods
## Equipment
* Digital Multimeter (DMM)
* DC Power Supply (DCPS)
* Soldering Station 
* Safety Glasses

## Organization
* Gather materials and equipment
>* Remember to use safety equipment when necessary 
* Create a OneNote page for note-taking
* Create an Excel for data collection 

## Procedures
### Objective 1: Learn Soldering
**Part 1-Series Circuit**
1. Use the DMM to measure the actual value of the resistors. Record the results in the table.
2. Build the series circuit shown below:
<img width="536" height="522" alt="image" src="https://github.com/user-attachments/assets/65f57a53-9ab0-4f9a-b93e-323b2d7c1cc3" />

Diagram 1: A simple series circuit

* Place the resistors in series
* Solder the resistors together on a solder breadboard
* Attach two wires (one to the beginning and one to the end of the series).
> * only solder one end of these wires; the other will be connected to the DCPS.

<img width="454" height="605" alt="image" src="https://github.com/user-attachments/assets/9779f071-b066-4cd6-992c-946c7486a66d" />

> Image 1: Soldering wires together on a solder breadboard.

### Objective 2: Analyze a Circuit
**Part 1 continued:**
1. Set the DCPS to 10V DC and connect the circuit to it.
2. Measure the voltage drop across each resistor in the circuit. Record the results in the table.
> * Remember that voltage must be measured in PARALLEL.
3. Measure the current in the circuit. Record the results in the table.
> * Make sure the DMM is set to DC
> * Remember that current must be measured in SERIES.

<img width="454" height="605" alt="image" src="https://github.com/user-attachments/assets/e9481a42-b063-4002-a64b-cf2846237a79" />

> Image 2: Measuring the current through the series circuit.

**Part 2-Parallel Circuit**

**2.1: KCL**
1. Use the DMM to measure the actual value of the resistors. Record the results in the table.
2. Build the circuit shown below on a regular prototyping breadboard.
<img width="1229" height="507" alt="image" src="https://github.com/user-attachments/assets/a5d05af7-0d1e-4d9b-956e-083453694c3d" />

Diagram 2: A simple parallel circuit 

3. Verify that the DCPS is set to 12 volts
> * Make sure it is set within .1V of the stated voltage
4. Use the DMM to measure the current through the resistors in the circuit. Record the results in the table.
> * Make sure the DMM is set to DC
> * Remember that current must be measured in SERIES.

**2.2-KVL:**
1. Measure the voltage across all resistors in the circuit. Record the results in the table.
> * Remember that voltage must be measured in PARALLEL.
2. Calculate the expected voltage drop of each resistor using Ohm's Law with the resistances and currents you recorded. 

**2.3-Thevenin and Norton**
1. Remove R(5). The circuit should look as follows:
<img width="923" height="626" alt="image" src="https://github.com/user-attachments/assets/136a540c-2015-45ad-96d1-cc7b512ab3bc" />

Diagram 3: How the circuit should look after removing R(5).

> * Notice that the current, I(3), only goes through R(4) now.
2. Measure the voltage across R(4).
> * This is where the load would be applied. It is the same as V(TH).
3. Measure the current using the DMM connected to the terminals of R(4). 
> * This will act as a short circuit. It will allow us to measure I(N).
4. Remove the DCPS and connect R(1) to the dissconnected ends of R(3) or R(4) with a single wire.
5. Measure the resistance for the whole passive circuit to find the equivalent resistance.
> * The DMM should be used as an Ohm meter here. The value found is R(TH) 

<img width="454" height="605" alt="image" src="https://github.com/user-attachments/assets/fee3e3e8-e745-4fe9-80ed-fd291d8a7fa5" />

>Figure 3: Finding the R(TH) of the circuit.
# Results
Part 1: Series Circuit
Voltage drop across each resistor in the series circuit found in diagram 1 and the current through the circuit.

<img width="550" height="300" alt="image" src="https://github.com/user-attachments/assets/8cf69bb4-e31e-4490-9c87-d1affa180144" />

Table 1: Voltage drop and Current measurements.


Part 2.1: KCL
After checking the Lead Connexion and DMM, the following currents were found in the parallel circuit.
<img width="715" height="285" alt="image" src="https://github.com/user-attachments/assets/567fa9ff-6769-4561-98f9-c0accbb0a2f9" />


Table 2: Current through Parallel Resistors.



Part 2.2: KVL
Using the same circuit, the following voltages were found using the DMM and calculated using Ohm's Law.
<img width="910" height="345" alt="image" src="https://github.com/user-attachments/assets/139e3d1e-5456-4396-a03a-c23750535cc7" />


Table 3: Found and Calculated Voltages.

Part 2.3: Thevenin and Norton
Using circuit analysis we were able to find the following values:

<img width="650" height="255" alt="image" src="https://github.com/user-attachments/assets/1db1d3a9-3179-4875-8e1c-b0cd2e31df0c" />

Table 4: Thevenin and Norton Values.


## Discussion
Discussion Question 1. Are the measured currents in agreement with Kirchhoff’s Current Law? 

Yes, the currents are in agreement with Kirchhoff's current law. The total current of the circuit is equal to the current through the first resistor, which in our case is equal to approximately 1.8 mA. The current through resistor one is also equal to the sum of currents through R2/3, R4, and R5/L, which were found to be 1.926mA, which is close to the expected current but slightly high. 

Discussion Question 2. Compare the measured values and the calculated values. Are these in agreement with Kirchhoff’s Voltage Law? 

Our voltages do not agree with Kirchhoff's Voltage Law. There may have been an error when finding the current, as a small enough current is almost impossible to accurately find with the given equipment in lab. This can also explain the slight discrepancy found in the discussion problem 1 where our currents did not add up effectively.  

Discussion Question 3. Calculate the power delivered by the power supply and the power dissipated by the resistors. Is the total power delivered equal to the total power dissipated?

Power is equal to voltage times the current. Therefore, to find the power in, you must take the voltage supplied to the circuit and multiply it by the total current. This Value will be equal to the total amount of power into the circuit. The power supply generates power therefor it is a positive value. Next, for each resistor, the power can be found by multiplying the value of the resistor (in Ohms) times the current squared (in Amps). The resistors dissipate power; it will be a negative number. The sum of these power numbers should equal zero.
<img width="369" height="297" alt="image" src="https://github.com/user-attachments/assets/ca28d2e0-438b-4547-95c8-104de0be36bf" />

> Table 5: Power values found in the circuit

Given that the total power does not equal zero, there must be an error somewhere within our calculation. However, the value is positive. This means that it is possible that not all the power was dissipated in the circuit.


Discussion Question 4. 

Using the following ChatGPT prompt, we were able to deduce that all calculated values are in agreement with the measured values. Thevenin Resistance is within .002 kOhms of each other (3.818 kOhms for measured and 3.82 kOhms for calculated), and Norton Current is within .03 mA of each other (2.56 mA for measured and 2.59 mA for calculated). Thevenin Voltage is within a reasonable range. However, there is a difference of .17 V between the two (9.73 for measured and 9.9 for calculated). 

<img width="640" height="495" alt="image" src="https://github.com/user-attachments/assets/7dc3b7f3-a9ca-4d78-bf1c-b49b641ec53b" />






## Conclusion


Learning how the parallel and series circuits work utilizing KVL, KCL, and Thevenin-Norton was the most important part of the lab conceptually. Seeing with both the equations and the multimeter how all of the currents and voltages relate to each other was very beneficial to see first hand. Getting the opportunity to get to solder the various components to the breadboard was also a very key component in this lab. Building that specific skill can be incredibly beneficial for us in the future and getting to learn the basics behind circuit board soldering was helpful. As mentioned in Discussion Question 2, some of our values do not align with KVL, so making sure we take the measurements and calculate the values correctly will me emphasized next lab.




