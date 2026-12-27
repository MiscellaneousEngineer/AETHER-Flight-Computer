Rev 0.1
**WARNING : WORK IN PROGRESS DOCUMENT - sections include text drafts, unfinished or unrevised paragraphs**

>[!Note] 
>The entire flight computer is composed of two identical PCBs and other components, with the operational architecture and integration details covered in the [[AETHER Flight Computer System Documentation]].
The following application notes are for one PCB ( referred to as the AETHER flight _controller_, covering design decisions and component choices, unless otherwise specified.

---
# RP2350 Selection criterion and component choices
- The RP2350B was chosen as it is an inexpensive but powerfull processor with a rich feature set, as well as suitable amounts of processing power for the application. Furthermore, I have personal experience with Raspberry PI chips and have found them to be good candidates for versatile hardware projects where cheap and relatively simple integration is required.
  
- Most of the component choices that are relevant to the electrical application of the chip stem from the [[RP-008280-DS-2-hardware-design-with-rp2350.pdf]] datasheet, with some additional independent design decisions.
>[!Note]
>The schematic features two same-package memory devices on schematic as of the first revision. The footprint is the WSON-8 Flash chip, placed on the QSPI execution memory bus of the RP2350. This format was chosen as it supports both the **2MB W25Q16JVZPIQ** _OR_ the **16MB W25Q128JVPIQ**. A USON-8 footprint is also available on the bus for a 8MB APS6404L-3SQR-ZR SRAM chip (or other compatible SRAM chips, with the same pinout and IC package).
## Failsafe architecture
- Only one board ever has control authority, although edge cases where both boot at the same time and try to take control at the same time are covered. The board with control authority is the one that boots first : when it boots, it checks the inter board bridge, pings, and if it gets no ping back, that means that their is either no board on the other side, or it's off. When the second board boots, it also pings, and the first board pings back. This second board know knows that there's a second board, already in charge, and goes into monitor mode. Despite this, a board can be defined as the master control board, and can take control from another board by stating this. If both boards are defined as master control boards, the deciding rule is once again who booted first.
### Shared 3.3V bus
- Each board in the control stack has it's own 3.3V regulator and source. For each board to be able to tie into a shared bus (and thus retain redundancy) the rail needs to pass through an ideal - diode IC so it can't be back-fed in case of a board failure
### Input / output monitoring
- In a two board configuration, one board monitors the other's activity, using it's own GPIO's, and the other board's stated intention (over the PIO bridge). If it starts detecting discrepancies or a board failure, it takes over control authority : either it can tell the other board to back off if it's something like a faulty sensor or dead GPIO for x reason, or it can kill the other board if it's not responding using the inter - board kill switch.
- To achieve this while avoiding cases where a malfunctioning board clogs up I/O, each shared I/O pad first passes through a parallel 10K resistor and a **TI SN74LVC2G125DCUR** buffer. The resistor allows each flight controller to read what's going on at the I/O pad, since the **TI SN74LVC2G125DCUR** is unidirectional, and the buffer chip is connected in such a way that a board wanting to take control must drive an active high on it's board to logic state low (if the buffer is unpowered, it's inputs remain high impedance)
```mermaid
flowchart LR
  GP([GPIO]) --> IOman
  AUTHORITY --> IOman
	IOman{"Hardware IO Managment - SN74 Logic gate buffer"}
	pad --> resin(10K Sense resistor) --> GP
	IOman -->|HIGH| reso(Output resistor) --> pad(Output pad)
	pad <--> Wire(To device)
```
>[!Architecture note]
>This design, allows for each board in the stack to remain independent of the others, while achieving multiple things :
>- Avoiding bringing down the whole backplane if a board is down
>- Allowing for conditional drive access to the backplane I/O
>- Allowing read access for any board with minimal impact on backplane behaviour (through the 10K sense resistor)
### Kill switch
- The RP2350 can effectively be shut down by holding it's RUN pin low. Each board is equipped with a KILL pad which allows for several boards in a stack to be able to cross-kill each other 

### Inter - board bridge
- An intermediary breakout and I/O management board is connected perpendicularly to the the main controller; which constitues the spine of the board.
# Power supply
- A 4.2V Li-Ion cell was chosen to provide the power for the flight controller, as this technology is fairly inexpensive, reliable, and fits the design constraints.
  The design thus features : 
	- A Li-Ion battery charger and BMS built into the system, based on the BQ24074 for charging and power path management and the **TI BQ29700DSER** for low level cell protection.
	- A fuel gauge to provide an accurate estimate on remaining time to enable power management and allow for power allocation depending on priority rules.
	- A DC-DC Buck/boost converter supplying a stable 3.3V to the board globally
	- A second order supply filter for the sensor array on the board to eliminate noise that may lead to errors and measurement inaccuracy.
### Buck converter
- The **TI TPS63802** was chosen for this role. The [[TI TPS63802DLAR.pdf]] datasheet was used to design the converter circuit, as well as the TI [Power Designer](https://webench.ti.com/power-designer/switching-regulator?base_pn=TPS63802&origin=ODS&litsection=device_support) referenced in the datasheet.
	  Using the Power designer workspace and the estimated operating parameters of the flight controller, the following schematic was drawn:
	  ![[TPS6380DLAR Schematic.png]]
	  This is a fairly typical application of the switching converter - Programming resistors and values pulled from the typical application scenario for the working range.
	  
	- The MODE pin is tied to a GPIO (Datasheet states "PFM/PWM mode selection. Set LOW for power save mode, set HIGH for forced PWM mode. It must not be left floating.") This enables FPWM operation on choice (Forced PWM) where the controller never enters PFM mode which would cause switching noise to drop under the MHZ range - This is a problem as the downstream supply filter for the sensory array operates in the MHZ range, and input behaviour has to be predicable - in PFM mode, it is not.
	  PFM is to be enabled when reliable sensor sampling is not needed (IDLE on the pad) and FPWM is enabled when the flight - armed status is triggered (meaning that telemetry logging starts - thus accurate measurements are required).
#### Further notes
- The following graphs show the current vs efficiency relationship, in PFM/PWM and FPWM respectively :
	![[TI Graph 10-5.png|309]]![[TI Graph 10-6.png|310]]

- The typical operating frequencies of the controller are as follows:
  ![[TI Graph 10-3.png|316]]![[TI Graph 10-4.png|319]]
>[!Note]
>In FPWM mode, the operating frequency of the regulator does not drop under 1MHZ and it's switching behavior is predictable, both of which are critical to ensure that the RC AVDD power supply filter does it's job, and thus that the downstream sensor provide accurate measurements.
### Battery charging
- The **TI BQ24074RGTR** battery charger IC was chosen for this role, design decisions for it's integration were based on information from the datasheet. Programming
#### Charging
- For a battery capacity of at least $500mAh$ with a max charge of ~ 0.8C
	$R_{ISET} = K_{ISET} \div I_{GHG}$ 
  	$K_{ISET} = 890A\ohm$ 
  	$R_{ISET} = 890A\ohm \div (0.5 \times 0.8) = 2225\ohm$
	The nearest standard value for this case is $2.2k\ohm$
- To calculate termination current resistor set value with a termination current of 10% of charging current ($400mA$) :
	$R_{ITERM} = I_{ITERM} \times R_{ISET} \div 0.030$ 
  	$I_{TERM} = 0.1 \times 400mA = 40mA$
  	$R_{ITERM} = I_{TERM} \times R_{ISET} \div 0.030 = 40 \times 2.2 \div 0.030 = 2933\ohm$
	The nearest standard value for this case is $3k\ohm$
	
- For a safety timer of 8 hours with a max charge of $~ 0.8C$
	$R_{TMR} = t_{MAXCHG} \div (10 \times K_{TMR})$ s
  	$K_{TMR} = 48s/k\ohm$ 
  	$R_{TMR} = (8hr \times 3600s/hr) \div (10 \times 48s/k\ohm) = 60k\ohm$
	The nearest standard value for this case is exactly our result : $60k\ohm$
	
---
#### Power path
- For a maximum input current of $1.5A$
  	$R_{ILIM} = K_{ILIM} \div I_{IMAX}$ 
  	$K_{ILIM} = 1550A\ohm$ 
  	$R_{ILIM} = 1550A\ohm \div 1.5A  = 1033\ohm$
	The nearest standard value is $1K\ohm$
#### Input protection

### Sensor supply and filtering
#### 1.1 : Overview
- The purpose of this section is to explain design choices and calculations behind the power supply filtering network that powers the sensors integrated into the flight controller. The sensor subsystem is fed directly off the **TI TPS63802** buck/boost regulator configured for a 3.3V output.
  
	- Although it fits its role well of providing high switching efficiency and a compact footprint for a fairly wide range of voltages, it's ==🔴fundamental operation introduces voltage and current disturbances into power supply==. These periodic disturbances are not a concern for most of the digital ICs on board the flight controller, but can be problematic for partially analog sensors, like those integrated onto the flight controller, providing essential information during flight.
	- The objective is to attenuate switching related disturbances before they reach the sensor supply pins, while maintaining adequate voltage regulation, transient response and power integrity.
#### 1.2 : Design objectives
- The filtering network must : 
	  1 : Attenuate the switching fundamental generated by the **TPS63802**
	  2: Attenuate higher-frequency switching harmonics
	  3: Reduce high frequency disturbances propagated through the power distribution network
	  4: Avoid excessive resonant amplification around the filter's natural frequency
	  5: Maintain sensor supply within it's operational voltage range
	  6: Support the combined sensor current without a out-of-parameter voltage drop
	  7: Minimise electromagnetic interference with nearby components
#### 1.3 Electrical & physical design constraints

- To estimate what parameters the filter will be working with, we can calculate several characteristics of upstream components :
##### Buck output ripple
- This comes from the buck's output inductor current ramping up and down at $f_{sw}$   $$D = \frac{V_{out}}{V_{in}}, \qquad \Delta I_L = \frac{(V_{in} - V_{out})\,D} {L_{buck}\, f_{sw}}, \qquad \Delta V_{in} \approx \frac{\Delta I_L}{8 f_{sw} C_{out}} + \Delta I_L \cdot ESR_{out}$$ This ripple is roughly triangular. Source : [TI application report SLVA477]
  
##### Damping
- With ceramic capacitors and a light load, $\zeta$ (quality factor) is so high that the filter will require deliberate dampening.
#### Architecture
- A first order RC filter provides an asymptotic attenuation slope of approximately $-20dB/dec$
- A second order RLC filter provides an asymptotic attenuation slope of approximately $-40dB/dec$ but can resonate. Rail load is so low ($10mA$) that we can get away with using an RC filter
  
- **TPS63802** FPWM frequency is approximately $1.2MHz \: \text{to} \: 1.6MHz$ across the estimated working range of input and output voltages
	- With some preliminary values for a typical low pass RC filter that gives attenuation at around 2kHz :
	  $R = 10\ohm$ and $C = 10µF$ (effective)
	  We get a filter that gives the following voltage divider equation  : $$V_{OUT} = \frac{\frac{1}{j\omega C}}{R + j\omega C} \times V_{IN}$$
	  Which gives the following transfer function : $$H(jf) = \frac{V_{OUT}}{V_{IN}} = \frac{1}{1 + j\omega RC}$$
	  And the following cut-off frequency and gain : $$f_c = \frac{\omega_c}{2\pi} = \frac{1}{2\pi RC} \:\:\:\: G_{dB} = 20\log_{10}(|H(f)|) = 20\log_{10}(\frac{1}{\sqrt{1 + (\omega RC)^2}})$$
	  
	- Our worst case (lowest frequency so lowest attenuation) is $1.2MHz$, so we apply with our values : $$G_{dB}  = 20\log_{10}( \frac{1}{\sqrt{1 + j \: (2\pi \times f \times  10\ohm \times 10µF)^2}})$$
	  And $$f_c = \frac{\omega_c}{2\pi} = \frac{1}{2\pi RC} = \frac{1}{2\pi \times 10\ohm \times 10µF} = 1591Hz$$
	  Gives the following bode plot
```desmos-graph
left=0.01
right=10000000
bottom=-90
top=10
xAxisLogarithmic=true
xAxisLabel=Frequency (Hz)
yAxisLabel=Frequency (dB)
---
R = 10 | hidden
C = 14 \times 10^{-6}| hidden
y=20 \times \log_{10}(\frac{1}{\sqrt{1 + (x \times 2 \times \pi \times R \times C)^2}})
```

  Formulas and fundamentals are pulled from PEI 4th Edition, alongside my own knowledge.
- Using *Ohm's law* we can estimate the voltage drop that the sensors see on the other side of the filter : $$U = RI = 10\ohm \times 10mA$$
  $$100mV = 10\ohm \times 10mA$$
  The sensors see 3.2V on their side of the filter, with all of them running : this is perfectly fine as they all have some flexibility on their input voltage, as does the RP2350 regarding logic level highs at 3.3V.
- The resistor is an 0603 rated for 100mW; $10 \times 0.010^2 = 0.001W \text{ (1mW)}$ so it's largely sufficient.
- The following ceramic capacitor is suitable : **CL21A226MAYNNNE**. It has an effective capacitance of 14µF at 3.3V (-37% capacitance), which is close enough to the target capacitance that it makes no significant difference.
  ![[CL21A226MAYNNNE DC BIAS.png|331]]![[CL21A226MAYNNNE ESR.png|329]]


## Sensors
- 3 main sensors are needed to provide useful and accurate telemetry during the rocket's flight:
	- A 6 AXIS IMU with the appropriate G force rating [[ST LSM6DSO32TR.pdf]]
	- A magnometer to provide orientation data of the rocket [[MEMSIC MMC5983MA.pdf]]
	- A barometer to provide high speed altitude estimation [[TE Connectivity MS561101BA03-50.pdf]]
- Other sensors are on board - a GPS, and temperature sensors on both boards and mounted externally on the rocket to provide accurate air temperature measurements
### Integration
- The dedicated SPI bus for the IMU and Gauss sensor has a data rate of around 100kB/s (see integration notes
##### IMU board integration notes
- **BUS choice** : The SPI bus is selected as it's fast and pin efficient as the data flow with gyro and accel measurements running at high speed produces significant overhead that I2C cannot handle (6.66Khz @ 14b per sample = 93kB/s >> I2C 400kHz capability)
- $100nF$ caps required on VCC and VDDIO for local power supply decoupling

##### Gauss sensor integration notes
- SPI, shares IMU bus, light overhead (1KHz @ 7b per sample =  7kB/s)
- **MEASUREMENTS WHEN RADIO TX ACTIVE SHOULD BE IGNORED, UNLESS ACTIVE TX_ON OFFSET APPLIED**
##### Barometer integration notes
- Runs on an I2C bus ( datasheet states that supposedly it's less noisy ) shared with the **MAX17048** (polled very rarely and can be scheduled) since it's data rate is much less and conversion at OSR 4096 takes 8.22 ms as per datasheet numbers (100hz @ 3b = 300b/s)
- **Board cleaning MUST be skipped to protect the sensor** - or sensor fit after.
- Address 0x76 or 0x77, depending on whether R16 **or** R17 is fit.

---
## Telemetry
-  An onboard flash chip, either the **Winbond W25N01GVZEIG** or the **Winbond W25Q128JVEIM** for storage capacities of 128MB and 16MB respectively provides a place to store high resolution telemetry data during flight for post flight analysis.
- A LoRa radio based on the **SEMTECH SX1262IMLTRT** provides a live data stream to a ground station to follow the rockets flight in real - time, and to provide recovery coordinates. 869.3 to 869.65 MHZ allows for 500mW transmission at a duty cycle of 10% or less. 22DBM
- The SD card slot on the board is not for active flight data logging : it's for data transfer post flight, after the rocket is on the ground.
### LoRa radio application notes
- **==🔴THE CAN OVER THE RF CIRCUIT MUST BE NON MAGNETIC, AND MADE FROM A NON FERROUS MATERIAL TO AVOID MAGNETIC SHOCK FROM DAMAGING THE SENSOR ON TAKEOFF==**
- Radio band : $869.4$ to $869.65 MHz$, (bandspace of $250kHz$) with a channel bandwidth of $125kHz$ leaves $62.5kHz$ on either side to stay within the right band.
- $V_{BAT}$ and $V_{BATIO}$ are fed from the primary on - board 3.3V regulator.
- DC-DC regulator for the radio is best. The following table describes recommended inductors for use in the regulator :
	Table 5-3: Recommended 15µH Inductors Reference Manufacturer Value (µH) Idc max (mA) Freq (MHz) DCR (ohm) Package (L x W x H in mm) LPS3010-153 Coilcraft 15 370 43 0.95 2.95 x 2.95 x 0.9 MLZ2012N150L TDK 15 90 40 0.47 2 x 1.25 x 1.25 MLZ2012M150W TDK 15 120 40 0.95 2 x 1.25 x 1.25 VLS2010ET-150M TDK 15 440 40 1.476 2 x 2 x 1 VLS2012ET-150M TDK 15 440 40 1.062 2 x 2 x 1.2
	We'll use the **MLZ2012M150W** as it's available on LCSC and is cheap.
	
- Crystal oscillator on DIO3 : It is recommended to use a TCXO (Temperature Compensated Crystal Oscillator) if the application is expected to have reduced heat dissipation or experience extreme temperature variation. Our rocket will experience both.
	  Semtech fits the NDK NT2016SF 32 MHz (END4263D) or Rakon RST2016N, the first of which is available on LCSC as C36338880. It is connected to XTA through a $220\ohm$ resistor and a $10pF$ DC-cut capacitor
	  
  For RF front end, we use the values from the BOM of the Semtech **SX1262MB1DAS**, characterised at 868 MHZ band operation at $+22dBm$, as in the following table :
#### BOM TABLE

| RefDes                                    | MPN                                                      | Geom             | Value       | Qty | Description                                                                  |
| ----------------------------------------- | -------------------------------------------------------- | ---------------- | ----------- | --- | ---------------------------------------------------------------------------- |
| U1                                        | SX1262IMLTRT                                             | VQFN24 4x4mm     | SX1262      | 1   | 150MHz to 960MHz Low Power Long Range Transceiver                            |
| U2                                        | PE4259                                                   | SC70-6           | PE4259      | 1   | SPDT High Power UltraCMOS 10 MHz - 3.0 GHz RF Switch                         |
| Resistors                                 |                                                          |                  |             |     |                                                                              |
| R2                                        | CRCW06030000Z0EAHP                                       | 0603             | 0R          | 1   | Thick Film Resistor ±1%, 1/4W                                                |
| R3                                        | CRCW0402100RFKED                                         | 0402             | 100R        | 1   | Thick Film Resistor ±1%, 1/16W                                               |
| R4                                        | CRCW0402100RFKED                                         | 0402             | 100R        | 1   | Thick Film Resistor ±1%, 1/16W                                               |
| R5                                        | CRCW0402220RJNED                                         | 0402             | 220R        | 1   | Thick Film Resistor ±5%, 1/16W                                               |
| R12                                       | CRCW04020000Z0ED                                         | 0402             | 0R          | 1   | Thick Film Resistor ±1%, 1/16W                                               |
| R13                                       | CRCW040210K0FKED                                         | 0402             | 10k         | 1   | Thick Film Resistor ±1%, 1/16W                                               |
| R15                                       | CRCW0402330RFKED                                         | 0402             | 330R        | 1   | Thick Film Resistor ±1%, 1/16W                                               |
| R16                                       | CRCW0402330RFKED                                         | 0402             | 330R        | 1   | Thick Film Resistor ±1%, 1/16W                                               |
| R18                                       | CRCW04020000Z0ED                                         | 0402             | 0R          | 1   | Thick Film Resistor ±1%, 1/16W - Configuration for SX1262                    |
| R868                                      | CRCW04020000Z0ED                                         | 0402             | 0R          | 1   | Thick Film Resistor ±1%, 1/16W                                               |
| SX1262                                    | CRCW040210K0FKED                                         | 0402             | 10k         | 1   | Thick Film Resistor ±1%, 1/16W                                               |
| FR0                                       | CRCW040210K0FKED                                         | 0402             | 10k         | 1   | Thick Film Resistor ±1%, 1/16W                                               |
| TCXO                                      | CRCW04020000Z0ED                                         | 0402             | 0R          | 1   | Thick Film Resistor ±1%, 1/16W                                               |
| Capacitors                                |                                                          |                  |             |     |                                                                              |
| C1                                        | GRM155R71C473KA01D                                       | 0402             | 47nF        | 1   | Multilayer ceramic capacitors X7R ±10%, 16V                                  |
| C2                                        | GJM1555C1H470JB01D                                       | 0402             | 47pF        | 1   | Multilayer ceramic capacitors C0G ±5%, 50V                                   |
| C4                                        | GJM1555C1H3R3BB01D                                       | 0402             | 3.3pF       | 1   | Multilayer ceramic capacitors C0G ±0.1pF, 50V                                |
| C5                                        | GJM1555C1H5R6CB01D                                       | 0402             | 5.6pF       | 1   | Multilayer ceramic capacitors C0G ±0.25pF, 50V                               |
| C6                                        | GJM1555C1H390JB01D                                       | 0402             | 39pF        | 1   | Multilayer ceramic capacitors C0G ±5%, 50V                                   |
| C7                                        | GJM1555C1H2R2BB01D                                       | 0402             | 2.2pF       | 1   | Multilayer ceramic capacitors C0G ±0.1pF, 50V                                |
| C8                                        | GJM1555C1H390JB01D                                       | 0402             | 39pF        | 1   | Multilayer ceramic capacitors C0G ±5%, 50V                                   |
| C9                                        | GJM1555C1H3R3BB01D                                       | 0402             | 3.3pF       | 1   | Multilayer ceramic capacitors C0G ±0.1pF, 50V                                |
| C10                                       | GJM1555C1H3R3BB01D                                       | 0402             | 3.3pF       | 1   | Multilayer ceramic capacitors C0G ±0.1pF, 50V                                |
| C11                                       | GJM1555C1H2R4BB01D                                       | 0402             | 2.4pF       | 1   | Multilayer ceramic capacitors C0G ±0.1pF, 50V                                |
| C12                                       | GJM1555C1H1R8BB01D                                       | 0402             | 1.8pF       | 1   | Multilayer ceramic capacitors C0G ±0.1pF, 50V                                |
| C14                                       | GRM155R72A102KA01D<br>**USED**<br>GCM155R72A102KA37D<br> | 0402             | 1nF         | 1   | Multilayer ceramic capacitors X7R ±10%, 100V                                 |
| C15                                       | GRM155R72A102KA01D                                       | 0402             | 1nF         | 1   | Multilayer ceramic capacitors X7R ±10%, 100V                                 |
| C16                                       | GRM155R61C105KA12D                                       | 0402             | 1uF         | 1   | Multilayer ceramic capacitors X5R ±10%, 16V                                  |
| C17                                       | GRM155R71A474KE01D                                       | 0402             | 470nF       | 1   | Multilayer ceramic capacitors X7R ±10%, 10V                                  |
| C18                                       | GRM155R71H104KE14D                                       | 0402             | 100nF       | 1   | Multilayer ceramic capacitors X7R ±10%, 50V                                  |
| C20                                       | GRM155R61C105KA12D                                       | 0402 (0603)      | 1uF         | 1   | Multilayer ceramic capacitors X5R ±10%, 16V                                  |
| C21                                       | GRM155R61C105KA12D                                       | 0402 (0603)      | 1uF         | 1   | Multilayer ceramic capacitors X5R ±10%, 16V                                  |
| C22                                       | GRM188Z71A106KA73D                                       | 0603 (0805)      | 10uF        | 1   | Multilayer ceramic capacitors X7R ±10%, 10V                                  |
| C23                                       | GRM155R71H104KE14D                                       | 0402             | 100nF       | 1   | Multilayer ceramic capacitors X7R ±10%, 50V                                  |
| C24                                       | GRM155R61C105KA12D                                       | 0402             | 1uF         | 1   | Multilayer ceramic capacitors X5R ±10%, 16V                                  |
| C26                                       | GRM188Z71A106KA73D                                       | 0603 (0805)      | 10uF        | 1   | Multilayer ceramic capacitors X7R ±10%, 10V                                  |
| C27                                       | GJM1555C1H100JB01D                                       | 0402             | 10pF        | 1   | Multilayer ceramic capacitors C0G ±5%, 50V                                   |
| C28                                       | GRM155R71H104KE14D                                       | 0402             | 100nF       | 1   | Multilayer ceramic capacitors X7R ±10%, 50V                                  |
| Inductors & Ferrites                      |                                                          |                  |             |     |                                                                              |
| L1                                        | LQW15AN47NJ00D                                           | 0402             | 47nH        | 1   | Wirewound Inductor ±5%                                                       |
| L2                                        | CRCW04020000Z0ED                                         | 0402             | 0R          | 1   | Thick Film Resistor ±1%, 1/16W                                               |
| L3                                        | LQW15AN2N5C00D                                           | 0402             | 2.5nH       | 1   | Wirewound Inductor ±0.2nH                                                    |
| L4                                        | LQW15AN4N7C00D                                           | 0402             | 4.7nH       | 1   | Wirewound Inductor ±0.2nH                                                    |
| L5                                        | LQW15AN9N1H00D                                           | 0402             | 9.1nH       | 1   | Wirewound Inductor ±3%                                                       |
| L6                                        | LQW15AN15NH00D                                           | 0402             | 15nH        | 1   | Wirewound Inductor ±3%                                                       |
| L7                                        | MLZ2012M150W                                             | 0805             | 15uH        | 1   | MLZ2012 Multilayer Shielded Inductor ±20% (populated)                        |
| or                                        | MLZ1608N100LT000                                         | 0603 (0805)      | 10uH        | -   | MLZ1608 Multilayer Shielded Inductor ±20% (recommended for new design)       |
| or                                        | MLZ1608N150LT000                                         | 0603 (0805)      | 15uH        | -   | MLZ1608 Multilayer Shielded Inductor ±20% (recommended for new design)       |
| FB1                                       | BLM15PG100SN1D                                           | 0402             | 10R @100MHz | 1   | Ferrite Bead 1A                                                              |
| LEDs and Diodes                           |                                                          |                  |             |     |                                                                              |
| Rx                                        | LTST-C193KGKT-5A                                         | SMT 1.6x0.8mm    | GREEN       | 1   | SMD LED 20mA or equivalent LED type                                          |
| Tx                                        | LTST-C193KRKT-5A                                         | SMT 1.6x0.8mm    | RED         | 1   | SMD LED 20mA or equivalent LED type                                          |
| Crystal & TCXO                            |                                                          |                  |             |     |                                                                              |
| Q2                                        | NT2016SF 32MHz END4263D                                  | 2.0x1.6mm        | 32.000MHz   | -   | 32.000MHz TCXO - NDK Reference: END4263D (new reference)                     |
| or                                        | RST2016N                                                 | 2.0x1.6mm        | 32.000MHz   | -   | 32.000MHz TCXO - Rakon Reference: T6393  (new reference)                     |
| Connectors and others (or P/N equivalent) |                                                          |                  |             |     |                                                                              |
| RFIO                                      | 142-0701-841                                             | SMA End Launch   | 50 Ohms     | 1   | SMA End launch jack receptacle for PCB mount                                 |
| J1                                        | 68000-108HLF                                             | Header 1x8       | 8 pins      | 1   | 8 Pins - Through hole single row male connector, Bottom side                 |
| J2                                        | 68000-110HLF                                             | Header 1x10      | 10 pins     | 1   | 10 Pins - Through hole single row male connector, Bottom side                |
| J3                                        | 68000-108HLF                                             | Header 1x8       | 8 pins      | 1   | 8 Pins - Through hole single row male connector, Bottom side                 |
| J4                                        | 68000-106HLF                                             | Header 1x6       | 6 pins      | 1   | 6 Pins - Through hole single row male connector, Bottom side                 |
| J1_DISP                                   | 75915-308LF                                              | Receptacle 1x8   | 8 pins      | 1   | 8 Pins - Through hole single row female receptacle, Top side                 |
| J2_DISP                                   | 75915-310LF                                              | Receptacle 1x10  | 10 pins     | 1   | 10 Pins - Through hole single row female receptacle, Top side                |
| J3_DISP                                   | 75915-308LF                                              | Receptacle 1x8   | 8 pins      | 1   | 8 Pins - Through hole single row female receptacle, Top side                 |
| J4_DISP                                   | 75915-306LF                                              | Receptacle 1x6   | 6 pins      | 1   | 6 Pins - Through hole single row female receptacle, Top side                 |
| VDD_RADIO                                 | 68000-102HLF                                             | Bridge 2p 2.54mm | 2 pins      | 1   | 2 Pins - Through hole single row male connector, Top side                    |
| Additional or optional components         |                                                          |                  |             |     |                                                                              |
| -                                         | M7566-05                                                 | Jumper 2.54mm    | -           | 1   | Red Jumper Socket 2.54mm on VDD_RADIO for DC supply or equivalent            |
| -                                         | BMI-S-209-F                                              | Shield           | -           | 0   | Standard Surface Mount Shield in two parts with BMI-S-209-C cover (optional) |
|                                           |                                                          |                  |             |     |                                                                              |
### Notes on board stack-up and trace sizes + placement rules
- The ground reference plane under the RF frontend (and ideally the whole LoRa circuit) should be as uninterrupted as possible
- Board stackup shoudl be [] following x layer distances and y requirements for characteristic 50 ohm impedance
- Dense via stitching is required around the whole circuit
- A brass can or copper can is utilized to isolate the circuit from potential radiated noise
### SD Card application notes
- Some TF cards still drive MISO even if CS is driven low : thus we put a buffer switch **SN74LVC1G125DBVR** to let us disconnect the card's MISO to avoid issues with other devices on the SPI bus
- 
---



### Sources
- Practical Electronics for Inventors 4th edition (Referenced as **PEI**)
- Official TI Documentation as following
	- datasheet A
	- datasheet B
	- application note A
- IC datasheets











#### A note on the use of Artificial Intelligence in this document
- AI was used for research and deep searches throughout the development of this document to accelerate my workflow. It was also used to assist me in phrasing things correctly, or making small corrections. However, no single part of this document is copy - pasted from an LLM's output, and all sources provided by an LLM were then independently verified. 
  
  This document uses my words, my knowledge and what I have learnt during this process. Before this document is marked as completed (rev.1), it will have been peer reviewed by other humans.
#### Reviewers
- Person A (standing)