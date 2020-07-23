The analog inputs can be oversampled, which means that multiple samples will be taken and averaged within the hardware. This will decrease the sample rate, but can increase the signal-to-noise ratio. The oversampling rate is set for all channels. Setting the oversampling to 128 increases the measure time by approximately 120 µs, so in most cases oversampling can be used without problems.

## Setting up the Oversampling Rate
<b><i>The oversampling rate can be set using:</i><br>
	SET OVERS n<br>

<b><i>To get the oversampling rate:</i><br>
	GET OVERS<br>
<b><i>The microcontroller will return:</i><br>
	OVERS n<br>

Where <b>n</b> sets the oversampling rate.<br>

The following table gives an overview of the oversampling rate, the corresponding <b>n</b> code and typical signal-to-noise ratio for each setting (taken from the AD7616 datasheet):
|n	|Oversampling rate	|SNR (dB)<br>±2.5V|SNR (dB)<br>±5V|SNR (dB)<br>10V|
|-------|-----------------------|-----------------|---------------|---------------|
|0	|Off	|87.5	|89.7	|90.8|
|1	|2	|88.1	|90.6	|91.8|
|2	|4	|89	|91.6	|92.9|
|3	|8	|89.9	|92.6	|93.9|
|4	|16	|91	|93.6	|94.9|
|5	|32	|92.6	|94.8	|95.8|
|6	|64	|93.9	|95.5	|96.2|
|7	|128	|94.4	|95.4	|95.9|

