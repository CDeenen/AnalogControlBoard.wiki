An emergency stop can be added to one or more of the digital or analog inputs, or it can be triggered through the serial port. When the stop is triggered, specified analog and digital outputs will be set to a specified value and inputting commands is blocked. This block has to be cleared before the device can function again.

## General
<b><i>Enable or disable emergency stop:</b></i><br>
	 <b>SET ESTOP EN n</b><br>
<b>n</b> is 0 for disable and 1 for enable.

<b><i>Trigger the emergency stop:</b></i><br>
	<b>STOP</b><br>

<b><i>Clear the emergency stop:</b></i><br>
	<b>SET ESTOP CLEAR</b><br>

## Inputs
<b><i>To set the digital input triggers:</b></i><br>
	<b>SET ESTOP IN Dn m s</b><br>

<b><i>To Set the analog input triggers:</b></i><br>
	<b>SET ESTOP IN AIch m s r</b><br>

<b>n</b> is the input pin number<br>
<b>ch</b> is the analog input channel<br>
<b>m</b> is the trigger mode,see table below<br>
<b>s</b> is the trigger value (digital: 0 = digital low, 1 = digital high. Analog: value).<br>

|m	|Digital Input	|Analog input				|
|-------|---------------|---------------------------------------|
|0	|Disabled	|Disabled				|
|1	|Enabled	|Input < Setpoint			|
|2	|NA		|Input > Setpoint			|
|3	|NA		|Input is within Setpoint ± Range	|
|4	|NA		|Input is outside Setpoint ± Range 	|

## Outputs
<b><i>To set the digital output settings:</b></i><br>
	<b>SET ESTOP OUT Dn m s</b><br>
<b><i>To set the analog output settings:</b></i><br>
	<b>SET ESTOP OUT AOch m s</b><br>

<b>n</b> is the digital input pin number<br>
<b>ch</b> is the analog input channel<br>
<b>m</b> is the enable (m = 0 disables the output, m = 1 enables it)<br>
<b>s</b> is the analog or digital setpoint.<br>
