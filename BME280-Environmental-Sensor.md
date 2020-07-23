The ACB can communicate with one or two BME280 environmental sensors. The BME280 can measure temperature, relative humidity and pressure. It can connect through SPI or I2C, for the ACB I2C is used, so the SDA and SCL lines have to be connected to either D14/D15 or D16/D17.<br>
<b>Datasheet:</b> https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bme280-ds002.pdf</b>

## Setting up the BME280 Sensor
<b><i>The BME280 sensor can be enabled or disabled using:</i><br></b>
	 <b>SET ENV EN n m</b><br>
<b><i>The enabled state of the BME280 can be gotten using:</i><br></b>
	<b>GET ENV EN n</b><br>
<b><i>The microcontroller will return:</i><br></b>
	<b>Env En n m</b><br></b>
<b>n</b> is the selected pins (when connected to D14/D15 n=0, when connected to D16/D17 n=1)<br>
<b>m</b> enables (m=1) or disables (m=0) the sensor.<br>
Due to the way the ACB is programmed, a reboot is necessary. Before rebooting save the current settings using “SET EEPROM SAVE ALL”.

## Reading Data from the BME280
<b><i>The temperature can be gotten using using:</i><br></b>
	 <b>GET ENV TEMP n</b><br>
<b><i>The microcontroller will return:</i><br></b>
	<b>TEMPn m</b><br>
<b>n</b> is the selected pins (when connected to D14/D15 n=0, when connected to D16/D17 n=1)<br>
<b>m</b> is the temperature in °C.

<b><i>The humidity can be gotten using using:</i><br></b>
	 <b>GET ENV HUM n</b><br>
<b><i>The microcontroller will return:</i><br></b>
	<b>HUMn m</b><br>
<b>n</b> is the selected pins (when connected to D14/D15 n=0, when connected to D16/D17 n=1)<br>
<b>m</b> is the relative humidity in %.

<b><i>The pressure can be gotten using using:</i><br></b>
	 <b>GET ENV PRESS n</b><br>
<b><i>The microcontroller will return:</i><br></b>
	<b>PRESSn m</b><br>
<b>n</b> is the selected pins (when connected to D14/D15 n=0, when connected to D16/D17 n=1)<br>
<b>m</b> is the pressure in hPa.

<b><i>The temperature, humidity and pressure can be gotten simultaniously using using:</i><br></b>
	 <b>GET ENV ALL n</b><br>
<b><i>The microcontroller will return:</i><br></b>
	<b>ENVn ALL m k l</b><br>
<b>n</b> is the selected pins (when connected to D14/D15 n=0, when connected to D16/D17 n=1)<br>
<b>m</b> is the temperature in °C<br>
<b>k</b> is the humidity in %<br>
<b>l</b> is the pressure in hPa.

## Setting up the BME280 for Multi Update
<b><i>The BME280 can be added to the Multi Update using:</i><br></b>
	<b>SET MULTI TEMP n m</b><br>
<b>SET MULTI HUM n m</b><br>
<b>SET MULTI PRESS n m</b><br>
<b><i>To get the state of the Multi Update:</i><br></b>
	<b>GET MULTI TEMP n</b><br>
<b>GET MULTI HUM n</b><br>
<b>GET MULTI PRESS n</b><br>
<b>n</b> is the selected pins (when connected to D14/D15 n=0, when connected to D16/D17 n=1)<br>
<b>m</b> adds (m=1) or removes (m=0) the sensor from the Multi Update.
