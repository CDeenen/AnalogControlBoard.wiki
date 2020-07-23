The monitor function will monitor specified analog inputs every 100ms. If one of these inputs falls outside a specified measurement range a digital pin is toggled.

## Enable
<b><i>To enable the monitor function:</b></i><br>
	<b>SET MONITOR EN n</b><br>

<b>n</b> is 1 (enabled) or 0 (disabled)

## Digital Outputs
<b><i>To set the digital output to be toggled:</b></i><br>
	<b>SET MONITOR OUT Dn m l</b><br>

<b>n</b> is the digital pin<br>
<b>m</b> is the state (0 will set the pin to low when triggered, 1 will set the pin to high when triggered, 2 will blink the output with default low, 3 will blink the output with default high)<br>
<b>l</b> is the blinking period in l*50 ms (l is max 255)<br>

## Analog Inputs
<b><i>To set the analog input to be monitored:</b></i><br>
	<b>SET MONITOR IN AIn m l h</b><br>

<b>n</b> is the analog input<br>
<b>m</b> is set to 0 (disable this input) or 1 (enable this input)<br>
<b>l</b> is the lower setpoint<br>
<b>h</b> is the higher setpoint<br>
