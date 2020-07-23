<b>Note: This function is currently only available on analog inputs (both as source and as target).</b><br>
It is possible to sum two analog channels.<br>

Summation takes place after calibration, and takes the shape of:<br>
	<b>result = Cht + x*Chs</b><br>
<b>Result</b> is the resulting value on the target channel (input returned to user or output set by DAC).<br>
<b>Cht</b> and <b>Chs</b> are the values at the target and source channels, respectively, after calibration. 
<b>x</b> is the summation factor.<br>

Each target channel can have one source channel. Be careful not to create feedback loops.<br>

<b><i>To enable summation:</i><br>
 SET SUM Ac EN n</b><br>
<b>c</b> is the analog target channel (must include I for input or O for output)<br>
<b>n</b> is the enable (0 = off, 1 is on).<br>

<b><i>To set the summation factor:</i><br>
 SET SUM Ac An x</b><br>
<b>c</b> is the analog target channel (must include I for input or O for output)<br>
<b>n</b> is the analog source channel (must include I for input or O for output)<br>
<b>x</b> is the summation factor.<br>
