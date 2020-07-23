## Power Inputs
The ACB can be powered through the PCI32 slot, or through the power connectors above the PCI32 slot, where the vertical connections are linked. VCC must be connected to a power supply that can provide between 5 and 5.5V. A 500 mA supply should be sufficient. Do not power VCC from the +15V, as you will probably blow the 5V regulator. The regulator circuit is designed to give an output of 4.92V, and has a dropout voltage of 30-60mV. This small tolerance is the result of a necessity to use a 5V supply that had to be regulated to power 5V ICs. This means that VCC should never drop below 4.98V, keep this in mind when selecting a power supply.<br>
A bipolar power supply is necessary to power the analog outputs. The board was designed for a voltage of ±15V at 200mA, but without modifications a voltage between ±12.5 and ±24V should be fine.<br>

Some slight modifications to the circuit allow variations in the power supply. Some things to keep in mind:<br>
•	The analog supplies of the LTC2666 can be supplied with a voltage between ±4.5 and ±15.75V. The analog output is rail-to-rail to a maximum of ±10V. So for the full output range the analog supplies should be at least ±10V.
•	The TPS7A39 dual voltage regulator is using the schematic set to an output of +12V on the positive output and -11.9 on the negative output. This can be lowered to +1.2V on the positive output and raised to 0V on the negative output by changing resistors R1, R2, R3 and R4 (see tables 4 and 5 on p.26 of the datasheet). The dropout voltage is 250-425mV and 275 – 325mV for the positive and negative LDO, respectively. 
•	If only positive output voltages are necessary, the negative output of the RPS7A39 can be set to 0 and the -15V pin can be tied to GND.
•	Single supply is possible if negative outputs are not required. An external 5 – 5.5V regulator will be required to power VCC from the +15V pin.

For example: to power the analog outputs from a ±12V supply, while keeping the full ±10V output range, changing R1 to 78.7kΩ and R4 to 90.9kΩ sets the outputs of the TPS7A39 to +10.56V and -10.81V for the positive and negative outputs, respectively. Accounting for the dropout voltages, +10.985V or higher and -11.135V or lower is required on the +15V and -15V pins, respectively.

## USB port
The USB port is the main communication method between the ACB and the computer. More information on the communication is given in Section 4. The USB port is located on the front of the ACB, on the lower left.<br>
Next to the FT232R chip (U4), two LEDs (D2 and D3) can be found that indicate traffic on the USB port.<br>

## Analog Inputs
16 analog inputs are available on the right side of the board. 12 of these are connected using MMCX connectors (AI0 trough AI11), and the inputs can be set to pseudodifferential (no jumper) and single-ended (with jumper). 4 of the inputs are connected through the pin header on the top (AI12 through AI15). These inputs are always single-ended, and referenced to ground. The input span is software selectable between ±2.5V, ±5V and ±10V. The absolute maximum potential on the inputs is ±21V.


## Analog Outputs
8 analog outputs are available on the left side of the board (AO0 through AO7). These are connected using MMCX connectors, and are always referenced to the common ground. The output span is software selectable between 0-5V, 0-10V, ±2.5V, ±5V and ±10V.

## GPIO Header
The GPIO Header contains 16 digital in/outputs, two 3.3V and two ground pins, divided over both sides of the board. It can be used for simple digital in and outputs, such as enable pins, or for more complex expansions using one of the protocols that’s available as secondary function. All digital pins are 3.3V, but are 5V tolerant.

More info on each pin can be found [here](https://github.com/CDeenen/AnalogControlBoard/wiki/GPIO-Header).

## PCI32 Slot and Header
The PCI32 slot contains the main power connections, various serial protocol connections and several GPIO. All digital pins can be used as GPIO and most pins have secondary or tertiary functions. These connections allow for inter-board communication with expansion boards.<br>
All the digital and power pins on the PCI slot are mirrored on the pin header next to the PCI slot. This allows expansions to be added without needing the PCI slot. Multiple expansion boards could be stacked on each other, as long as there are no pin conflicts.<br>

The ‘1’ and ‘20’ on the silkscreen indicate pins 1 and 20 of the header, respectively.<br>
All digital pins are 3.3V, but are 5V tolerant.

More info on each pin can be found [here](https://github.com/CDeenen/AnalogControlBoard/wiki/PCI-32-Header).

## Ethernet Header
The ethernet header allows the addition of ethernet communication. If ethernet is not used, the pins can be used as GPIO.<br>
All digital pins are 3.3V, but are 5V tolerant.

More info on each pin can be found [here](https://github.com/CDeenen/AnalogControlBoard/wiki/Ethernet-Header).

## Indicator LED
Above the GPIO header, an indicator LED is added (D1). This LED blinks once per second to indicate that the board is still alive. If it stops blinking, something went wrong, and the board needs to be reset. Please provide information of what went wrong, so any bugs can be fixed. Report it to: c.deenen@outlook.com.<br>

If desired, the LED can be used for a different purpose. It is connected to pin P2.13.

## Reset Switch
The reset switch, on the back of the board, behind the USB connector, allows the microcontroller to be reset, in case something goes wrong. Please provide information of what went wrong, so any bugs can be fixed. Report it to: c.deenen@outlook.com. 

## Vbat
Vbat is an optional connection to keep the RTC (real-time clock) powered using a battery, allowing the ACB to keep time, even when power is removed. Connect a battery (or other power source) that provides between 2.1 and 3.6V.

## Jumpers
The ACB has some jumpers in order to setup some parts of the board. <br>

On the front, next to the microcontroller J1 can be found, which clears the EEPROM when it is bridged during boot. This resets the configuration to its defaults, allowing configuration errors to be removed. Don’t forget to remove the jumper after use. If desired, the jumper can be used for something different, bridging it connects pin P0.25 to GND.<br>

Next to each analog input, a jumper can be found to change the analog input from pseudo-differential (no jumper) to single-ended (with jumper). The jumper connects the analog return to ground.<br>

Jumper J0 is not used.
