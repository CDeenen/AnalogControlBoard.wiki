The ACB has 32 digital pins, D0-D31. Most of these pins have a secondary function, besides GPIO. Each pin has internal pull up and pull down resistors that can be enabled or disabled.
By default all pins act as digital inputs without internal pullups.

## Setting up the Digital Pinmodes
<b><i>The mode of a pin can be set using:</b></i><br>
	 <b>SET PINMODE Dn m</b><br>

<b><i>The mode of a pin can be read using:</b></i><br>
	<b>GET PINMODE Dn</b><br>

<b><i>The microcontroller will return:</b></i><br>
	<b>PINMODE Dn m</b><br>

<b>n</b> is the pin number<br>
<b>m</b> determines the mode of that pin:
|m	|Pinmode				|
|-------|---------------------------------------|
|0	|Input					|
|1	|Input + internal pull up resistor	|
|2	|Input + internal pull down resistor	|
|3	|Output					|
|4	|PWM output				|
|5	|I2C bus				|
|6	|SPI bus				|
|7	|UART bus				|
