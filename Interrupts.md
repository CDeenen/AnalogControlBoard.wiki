Using interrupts, an input will be monitored for an input change. For digital inputs this can be set to a rising signal, a falling signal or any change. For the analog inputs a setpoint is defined and an interrupt will be triggered if the signal is either below, above or within a set range. If an interrupt is triggered, a message is sent over the serial port.<br>

Currently, all interrupts are handled by software. There are hardware interrupts on pins D12 and D13, but they are not used.

## Setting up the Interrupt Inputs
### Digital Inputs
<b><i>To set a digital input as interrupt:</b></i><br>
	<b>SET INT Dn m</b><br>
<b><i>To get the interrupt mode of a digital input:</b></i><br>
	<b>GET INT Dn</b><br>
<b><i>The microcontroller will return:</b></i><br>
	<b>INTMODE Dn m</b><br>
<b><i>If an interrupt is triggered, the microcontroller will send:</b></i><br>
	<b>INT Dn x</b><br>
<b>n</b> is the pin number<br>
<b>x</b> is the measured value<br>
<b>m</b> is the trigger mode:<br>
|m	|Trigger mode	|
|-------|---------------|
|0	|Disabled	|
|1	|Any edge	|
|2	|Rising edge	|
|3	|Falling edge	|
	
### Analog Inputs
<b><i>To set an analog input as interrupt:</b></i><br>
	<b>SET INT AIn m s r</b><br>
<b><i>To get the interrupt mode of an analog input:</b></i><br>
	<b>GET INT AIn</b><br>
<b><i>The microcontroller will return:</b></i><br>
	<b>INTMODE AIn m</b><br>
<b><i>If an interrupt is triggered, the microcontroller will send:</b></i><br>
	<b>INT AIn x</b><br>
<b>n</b> is the analog input channel<br>
<b>x</b> is the measured value<br>
<b>m</b> is the trigger mode<br>
<b>s</b> is the setpoint<br>
<b>r</b> is the range (if m = 3 or m = 4)<br>
|m	|Trigger mode				|
|-------|---------------------------------------|
|0	|Disabled				|
|1	|Input < Setpoint			|
|2	|Input > Setpoint			|
|3	|Input is within Setpoint ± Range	|
|4	|Input is outside Setpoint ± Range 	|

