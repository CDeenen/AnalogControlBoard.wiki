The digital inputs and outputs can be inverted, resulting in a high signal when a digital input is low, and a low signal when a digital input is high, and similar for digital outputs. This might be necessary when direct control of a pin through commands is not possible or desirable, for example, when linking a digital input to a digital output using the linking function.

When inverting is enabled for a GPIO pin, it is set independent on whether the pin is an input or an output (it is ignored for all other functions of that pin), so when inverting is enabled for D2 as an input, it will still be enabled when D2 is set to an output.

## Setup
<b><i>To set a pin to invert:</b></i><br>
	<b>SET INVERT Dn m</b><br>

<b>n</b> is the digital pin (0-31)<br>
<b>m</b> is the enable (0 = off, 1 = on)<br>
