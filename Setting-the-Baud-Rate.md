The baud rate is a measure of the communication speed, where 115200 equals 115200 pulses per second (essentially 115200 bps). 

<b><i>The baud rate can be changed by sending:</i><br>
	SET BAUD n<br>

<b><i>To get the current baud rate:<br>
	GET BAUD<br>
	The microcontroller will return:<br>
		BAUD n<br>


Where ‘<b>n</b>’ equals the desired baud rate.<br>

Below is a list of commonly used settings. The bold values are the most commonly used baud rates. Lower rates result in lower transmission speeds, but they are more reliable, higher baud rates are the opposite. Up to 115200 should pose no problem, 115200 is therefore the recommended baud rate. Only go higher if you absolutely need the higher speed. Only go lower if you encounter problems, or if there are compatibility issues.

|Baud rate|
|---------|
|300|
|600|
|1200|
|2400|
|4800|
|<b>9600</b>|
|14400|
|<b>19200</b>|
|28800|
|38400|
|57600|
|<b>115200</b>|
|128000|
|153600|
|230400|
|256000|
|460800|
|921600|
