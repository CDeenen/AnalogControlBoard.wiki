<b><i>The potential at the analog inputs can be gotten using:</b></i><br>
	 <b>GET POT AIn</b><br>
<b><i>The microcontroller will return:</b></i><br>
	<b>POT AIn m</b><br>

<b>n</b> is the channel<br>
<b>m</b> is the measured value after calibration<br>

For channels 0 through 11 the analog inputs can be set to either pseudodifferential or single-ended using the jumpers next to each MMCX connector. When no jumper is present, the channel acts as a pseudodifferential input, with a jumper present the input is referenced to ground, resulting in a single-ended input.
Channels 12 through 15 are always referenced to ground, and therefore always single-ended.
