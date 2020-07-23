The span of a DAC or ADC determines the minimum and maximum potentials that can be read or set. It defaults to their maximum value of ±10V, and can be reduced to ±5V or ±2.5V for the analog inputs and ±5V, ±2.5V, 0-5V and 0-10V for the analog outputs. Lowering the span increases the resolution, because the full 16 bits can then be utilized on a smaller range.

## Setting up the Input and Output Span
### Input Span
<b><i>The input span can be set using:</i><br>
	SET SPAN AIch n<br>

<b><i>To get the input span:</i><br>
	GET SPAN AIch<br>
<b><i>The microcontroller returns:</i><br>
	SPAN AIch n<br>

Where <b>ch</b> is the channel: <br>
0-15 for individual channels <br>
16 for all channels (only for ‘set’)<br>

<b>n</b> sets the span. <br>
The following table gives an overview of the spans, their ‘n’ code and resolution.
|n	|Span	|µV/bit|
|-------|-------|------|
|0	|±2.5V	|76.3  |
|1	|±5V	|153   |
|2	|±10V	|305   |

### Output Span
<b><i>The output span can be set using:</i><br>
	SET SPAN AOch n<br>

<b><i>To get the output span:</i><br>
	GET SPAN AOch<br>
<b><i>The microcontroller will return:</i><br>
		SPAN AOch n<br>

Where <b>ch</b> is the channel: <br>
0-7 for individual output channels <br>
8 for all channels (only for ‘set’)<br>

<b>n</b> sets the span. <br>
The following table gives an overview of the spans, their ‘n’ code and resolution.
|n	|Span	|µV/bit|
|-------|-------|------|
|0	|±2.5V	|76.3  |
|1	|±5V	|153   |
|2	|±10V	|305   |
|3	|0-5V	|76.3  |
|4	|0-10V	|153   |
