# 2.-Design-implement-and-simulatioin-of-Integrator-and-Differentiator
**AIM:**
To design , implement and simulate  an integrator and differentiator circuits

**APPARATUS  and SOFTWARE REQUIRED:**
| S.No | Name of the Apparatus | Range | Quantity |
|------|-----------------------|-------|----------|
| 1 | Signal Generator | 3 MHz | 1 |
| 2 | DSO | 30 MHz | 1 |
| 3 | Dual RPS | (0 – 30) V | 1 |
| 4 | Op-Amp | µA741 | 1 |
| 5 | Bread Board | – | 1 |
| 6 | Resistors | 1K, 10K, 100K | 2 |
| 7 | Capacitors | 0.1µF, 0.01µF | 1 |
| 8 | Connecting wires and probes | As required | – |
| 9 | LT SPICE software | – | – |

**THEORY:**

**INTEGRATOR**
A circuit in which the output voltage waveform is the integral of the input voltage waveform is the integrator. Such a circuit is obtained by using a basic inverting amplifier configuration if the feedback resistor Rf is replaced by a capacitor Cf . The expression for the output voltage is given as,
Vo = - (1/Rf C1 ) ∫ Vi dt

Here the negative sign indicates that the output voltage is 180 0 out of phase with the input signal. Normally between fa and fb the circuit acts as an integrator. Generally, the value of fa < fb . The input signal will be integrated properly if the Time period T of the signal is larger than or equal to Rf Cf . That is,
T ≥ Rf Cf

The integrator is most commonly used in analog computers and ADC and signal-wave shaping circuits.

**DESIGN:**
 
To obtain the output of an Integrator circuit with component values R1Cf = 0.1ms , Rf = 10 R1 and Cf = 0.01 µF and also if 1 V peak square wave at 1000Hz is applied as input.
We know the frequency at which the gain is 0 dB, fb = 1 / (2π R1 Cf) Therefore fb = 	 Since fb = 10 fa , and also the gain limiting frequency fa = 1 / (2π Rf Cf)
We get , R1 =	and hence Rf = 	

**DIFFEERENTIATOR:**

The differentiator circuit performs the mathematical operation of differentiation; that is, the output waveform is the derivative of the input waveform. The differentiator may be constructed from a basic inverting amplifier if an input resistor R1 is replaced by a capacitor C1 . The expression for the output voltage is given as,
Vo = - Rf C1 ( dVi /dt )

Here the negative sign indicates that the output voltage is 180 0 out of phase with the input signal. A resistor Rcomp = Rf is normally connected to the non-inverting input terminal of the op-amp to compensate for the input bias current. A workable differentiator can be designed by implementing the following steps:
1.	Select fa equal to the highest frequency of the input signal to be differentiated. Then, assuming a value of C1 < 1 µF, calculate the value of Rf.
2.	Choose fb = 20 fa and calculate the values of R1 and Cf so that R1C1 = Rf Cf.

The differentiator is most commonly used in wave shaping circuits to detect high frequency components in an input signal and also as a rate–of–change detector in FM modulators.
 
**DESIGN (DIFFERENTIATOR):**

Design an op-amp differentiator that will differentiate an input signal with fmax = 100HZ Select fa = fmax = 100 HZ = 1 / 2πRFC1
Let C1 = 0.1μF
Then RF = 1 / 2π(102)(10-7)
= 15.9KΩ
Now choose fb = 10fa = 1 / 2πR1C1 Therefore, R1 = 1 / 2π(103)(10-7)
= 1.59KΩ Since RFCF = R1C1
We get, CF = (1.59*103*10-7) / 15.9*103
= 0.01μF


**PROCEDURE:**
1.	Connections are given as per the circuit diagram
2. + Vcc and - Vcc supply is given to the power supply terminal of the Op-Amp IC.
3.	By adjusting the amplitude and frequency knobs of the function generator, appropriate input voltage is applied to the inverting input terminal of the Op- Amp.
4.	The output voltage is obtained in the CRO and the input and output voltage waveforms are plotted in a graph sheet.

 
**INTEGRATOR:**
  **CIRCUIT DIAGRAM**
  
<img width="699" height="424" alt="image" src="https://github.com/user-attachments/assets/c8e8bfcf-7d98-46a0-b5c9-dea08d136027" />


  **MODEL GRAPH:**
  
 <img width="556" height="381" alt="image" src="https://github.com/user-attachments/assets/ccf3e155-666e-488a-a0b9-4e0160b4a219" />
<img width="847" height="552" alt="image" src="https://github.com/user-attachments/assets/2ae3174a-8b55-4159-8722-eb2df43cd7f5" />


  **TABULATION:**

 <img width="2550" height="1318" alt="Analog ICs readings_page-0004" src="https://github.com/user-attachments/assets/7acc5496-107d-46c2-9fed-746b48489ad2" />

<img width="1676" height="2310" alt="d4d26419-e96a-4d5f-9f10-005cd3d14c44-0003" src="https://github.com/user-attachments/assets/4575476a-9cf2-485b-b809-7b58d021354f" />

**DIFFERENTIATOR:**
  **CIRCUIT DIAGRAM**

<img width="760" height="414" alt="image" src="https://github.com/user-attachments/assets/ab783a33-e9fb-4921-ae09-d1d8ac1cb48d" />


  **MODEL GRAPH:**

<img width="688" height="479" alt="image" src="https://github.com/user-attachments/assets/c7e9cd8f-d193-4218-b018-7e208bb76273" />

<img width="757" height="447" alt="image" src="https://github.com/user-attachments/assets/4e796323-e261-4361-99bd-64bacb71a5f3" />


  **TABULATION:**
<img width="2550" height="1368" alt="Analog ICs readings_page-0005" src="https://github.com/user-attachments/assets/3b63ffa7-cb35-4130-8c79-82afd9796fa7" />

<img width="1687" height="2310" alt="d4d26419-e96a-4d5f-9f10-005cd3d14c44-0004" src="https://github.com/user-attachments/assets/465f676b-fdb0-44f2-a7c3-b83dc7bcfc9e" />

 

**LT-SPICE Tool:PROCEDURE:**
•	Double click on LT-Spice icon.
•	New schematic window open.
•	Pick and paste the required component from the library and draw the circuit diagram .
•	Complete the connection.
•	Save the file by giving file name.
•	Click on the run option ->click advanced open ->select Ac analysis->enter the amplitude time delay stop time value.
•	Click on the run option ->simulation window opens->place the probe ->output graph is obtained.
 
  **LT SPICE**
  **CIRCUIT and Waveform**
  ### Integrator 
  
<img width="692" height="636" alt="image" src="https://github.com/user-attachments/assets/9b8a3f21-c446-4fc5-b97b-37ccea2886c8" />

<img width="903" height="1151" alt="image" src="https://github.com/user-attachments/assets/4cccb651-6ffd-47c8-a648-907868aa0f81" />

<img width="915" height="1167" alt="image" src="https://github.com/user-attachments/assets/92f3c580-ac9f-4e11-b2da-76033905ab78" />

### Differentiator
<img width="720" height="856" alt="image" src="https://github.com/user-attachments/assets/6e39886b-93cf-48c4-91ce-f777d17da1e6" />

<img width="720" height="1029" alt="image" src="https://github.com/user-attachments/assets/7e68758a-97c6-4457-ba14-b8b038db53d2" />

<img width="720" height="1020" alt="image" src="https://github.com/user-attachments/assets/ecdc536d-4d6c-44b9-baf2-089fd87f2d58" />

**RESULT:**
Thus the Integrator and Differentiator are designed and simulated performance was successfully tested using op-amp IC 741 and LT SPICE.
