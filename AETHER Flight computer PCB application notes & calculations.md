

Note that the entire flight computer is composed of two identical PCBs and other components, with the operational architecture and integration details covered in the [[AETHER Flight Computer System Documentation]].
The following application notes are for one PCB, covering design decisions and component choices, unless otherwise specified.
### RP2350 Selection criterion and component choices
- The RP2350B was chosen as it is an inexpensive processor with a rich feature set, as well as suitable amounts of processing power for the application.
- Most of the component choices that are relevant to the electrical application of the chip stem from the [[RP-008280-DS-2-hardware-design-with-rp2350.pdf]] datasheet, with some additional independent design decisions.  
- Notably : the design features a footprint for a WSON-8 Flash chip on the QSPI execution memory bus of the RP2350. This format was chosen as it supports both the 2MB W25Q16JVZPIQ **OR** the 16MB W25Q128JVPIQ. A USON-8 footprint is also available on the bus for a 8MB APS6404L-3SQR-ZR SRAM chip (or other compatible SRAM chips, with the same pinout and IC package)
### Power supply
#### Overview
- A 4.2V Li-Ion cell was chosen to provide the power for the flight computer, as this technology is fairly inexpensive, reliable, and fits the design constraints.
  The design thus features : 
	- A Li-Ion battery charger and BMS built into the system
	- A fuel gauge to provide an accurate estimate on remaining time to enable power management and allow for power allocation depending on priority rules.
	- A DC-DC Buck converter supplying 3.3V to the board globally
	- A second order supply filter for the sensor array on the board to eliminate noise that may lead to errors and measurement inaccuracy.
#### Buck converter
- The **TI TPS63802** was chosen for this role. The [[TI TPS63802DLAR.pdf]] datasheet was used to design the converter circuit, as well as the TI [Power Designer](https://webench.ti.com/power-designer/switching-regulator?base_pn=TPS63802&origin=ODS&litsection=device_support) referenced in the datasheet.
	  Using the Power designer workspace and the estimated operating parameters of the flight computer, the following schematic was drawn:
	  
	- The MODE pin is tied to VDD (Datasheet states "PFM/PWM mode selection. Set LOW for power save mode, set HIGH for forced PWM mode. It must not be left floating.") This enables FPWM operation (Forced PWM) where the controller never enters PFM mode which would cause switching noise to drop under the MHZ range - This is a problem as the downstream supply filter for the sensory array operates in the MHZ range, and input behaviour has to be predicable - in PFM mode, it is not. Furthermore, this decision was not done on the sole criteria of the supply filter : The efficiency gain is significant under 10$mA$ - the RP2350 alone draws ~20$mA$ in a regular code execution mode.
	  
	- The loss in efficiency is acceptable for the application, as graphs 10-5 and 10-6 in the datasheet show:
		![[Pasted image 20261129180003.png|300]]![[Pasted image 20261129180029.png|301]]
	- The typical operating frequencies of the controller are as follows:
		![[Pasted image 20261129180603.png|296]]![[Pasted image 20261129180620.png|295]]
		Most importantly, the operating frequency of the regulator does not drop under 1MHZ and it's switching behavior is predictable, which is critical for downstream components
### Battery charging
- The **SLM6300** charger was chose for this application as it's compact, cheap and fits the requirements. The following calculations are in reference to formulas in the datasheet [[SLM6300_EN.pdf]], unless otherwise specified.
- This charging chip can be put in parallel to all the other chips in the power system - which is ideal, as current does not need to feed through the charging circuit when the board is operation, removing a point of failure and of parasitic power draw.
#### Charging current selection
- As stated in **Charging current selection**: $$ I_{bat} = 0.0667 \div R_s $$ Where $I_{bat}$ is the battery charging current and $R_s$ is the resistance of the programming resistor between pins _Vs_ and _Bat_. Thus $R_s = 0.0667 \div I_{bat}$
  For an eventual battery of 500mAh charging at a typical 1C, we obtain :
  $R_s = 0.0667 / 0.50 = 0.1334 \ohm$
  
  Let's round this value up to $0.135\ohm$ to make it easier to find a suitable resistance - we can make this resistance with two $0.27\ohm$ resistors in parallel - which is convenient as this a common value.
#### Inductance selection
- As stated in **Inductance Selection**: $$\Delta I = \frac{1}{L \times FS}(\frac{V_{IN}-V_{BAT}}{V_{IN}}) \times V_{BAT}$$
  Where $\Delta I$ is the inductance ripple and $FS$ Is the switching frequency. $\Delta I$ must be $1/10^{th}$ of the constant charge value.
- Using datasheet values we know that $FS = 550kHz$. Our $V_{IN}$ corresponds to the 5V USB voltage requested by the USB-C port on the board. $V_{BAT}$  should be the worst case battery voltage such as $V_{BAT} = 2.9V$.
  We also calculate our $\Delta I = \frac{1}{10} (0.0667 \div 0.135) = 0.050 A$ (Note : this corresponds to the pre-charge current as well)
  
  Rearranging the equation to give $L$ : $$L = \frac{1 \times (\frac{V_{IN} - V_{BAT} }{V_{IN}}) \times V_{BAT}}{\Delta I \times FS}$$
- Using our values, we obtain : $$L = \frac{1 \times (\frac{5 - 2.9 }{5}) \times 2.9}{0.05 \times 550 000} = 44.2µH$$The specification in the datasheet is that $2.2µH \leq L \leq 10µH$. Our result is problematic, even if correct. Pending verification of the manufacturer, a 20µH inductor with the correct characteristics (1A saturation current, DCR < 150m$\ohm$) will be selected as it's the middle ground that avoids straying too far from the manufacturer specification.
#### Output capacitors
### Sensor supply and filtering
#### 1.1 : Overview
- The purpose of this section is to explain design choices and calculations behind the power supply filtering network that powers the sensors integrated into the flight computer. The sensor subsystem is fed directly off the 3.3V switching regulator (**TI TPS63802**). 
  
- Although it fits its role well of providing high switching efficiency and a compact footprint for a fairly wide range of voltages, it's fundamental operation introduces voltage and current disturbances into power supply. These periodic disturbances are not a concern for most of the digital ICs on board the flight computer, but can be problematic for partially analog sensors, like those integrated onto the flight computer, providing essential information during flight.
  
- The objective is to attenuate switching related disturbances before they reach the sensor supply pins, while maintaining adequate voltage regulation, transient response and power integrity.
#### 1.2 : Design objective
	  



``` desmos-graph
y=x
```