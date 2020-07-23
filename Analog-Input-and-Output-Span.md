The span of a DAC or ADC determines the minimum and maximum potentials that can be read or set. It defaults to their maximum value of ±10V, and can be reduced to ±5V or ±2.5V for the analog inputs and ±5V, ±2.5V, 0-5V and 0-10V for the analog outputs. Lowering the span increases the resolution, because the full 16 bits can then be utilized on a smaller range.

## Setting up the Input and Output Span
<b><i>The input span can be set using:</i><br>
	SET SPAN AIch n<br>

<b><i>To get the input span:</i><br>
	GET SPAN AIch<br>
<b><i>The microcontroller returns:</i><br>
	SPAN AIch n<br>

<b><i>The output span can be set using:</i><br>
	SET SPAN AOch n<br>

<b><i>To get the output span:</i><br>
	GET SPAN AOch<br>
<b><i>The microcontroller will return:</i><br>
		SPAN AOch n<br>

Where <b>ch</b> is the channel: <br>
Outputs: 0-7 for individual output channels, 8 for all channels (only for ‘set’)<br>
Inputs: 0-15 for individual channels, 16 for all channels (only for ‘set’)<br>

<b>n</b> sets the span. <br>
The following table gives an overview of the spans, their ‘n’ code and resolution.
|Span	                |n	|µV/bit|
|-----------------------|-------|------|
|±2.5V	                |0	|76.3  |
|±5V	                |1	|153   |
|±10V	                |2	|305   |
|0-5V (output only)	|3	|76.3  |
|0-10V (output only)	|4	|153   |
