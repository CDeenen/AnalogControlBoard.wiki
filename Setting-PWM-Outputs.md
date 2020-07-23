PWM output is available on pins D2-D5, D27 and D27. PWM must be set as pinmode for the specific pin, otherwise an error message is returned. 

## Duty Cycle/ Pulse Width
Either the duty cycle or the pulse width can be set for a PWM output.

### Duty Cycle
<b><i>The PWM duty cycle can be set using:</b></i><br>
	<b>SET PWM DUTY Dn m</b><br>

<b>n</b> is the digital pin
<b>m</b> is the duty cycle between 0 and 100%, m accepts floating point numbers.

### Pulse Width
<b><i>The PWM pulse width can be set using:</b></i><br>
	 <b>SET PWM WIDTH Dn m</b><br>

<b>n</b> is the digital pin
<b>m</b> is the pulse width in µs, m accepts floating point numbers. The minimum pulse width is 41.7ns, and the value must be a multiple of 41.7ns.

## Frequency/Period
Either the PWM frequency or period can be set (it is the same for all PWM outputs).<br>
Note that at high frequencies (or short periods) the PWM resolution greatly decreases, because the pulse width must be a multiple of 41.7ns.

### Period
<b><i>The PWM period can be set using:</b></i><br>
	<b>SET PWM PERIOD n</b><br>

<b>n</b> is the period is µs, n accepts floating point numbers. The minimum pulse width is 83.3ns, and the value must be a multiple of 41.7ns.

### Frequency
<b><i>The PWM frequency can be set using:</b></i><br>
	<b>SET PWM FREQ n</b><br>

<b>n</b> is the frequency in Hz. The maximum PWM frequency is 12MHz.


