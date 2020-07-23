This is a list of the IC's (integrated circuits) used on the ACB, with some basic information.

## Microcontroller 
<b>Device:</b> LPC1768<br>
<b>Manufacturer:</b> NXP<br>
<b>Description:</b> ARM Cortex-M3 microcontroller running at 96MHz. It has 35KB RAM, 512KB FLASH. The following functions are available on this PCB: USB Host/Device, Ethernet, 2x SPI, 2x I2C, 2x UART, 4x PWM, up to 30x GPIO.<br>
<b>Datasheet:</b> https://www.nxp.com/docs/en/data-sheet/LPC1769_68_67_66_65_64_63.pdf<br>
<b>Manual:</b> https://www.nxp.com/docs/en/user-guide/UM10360.pdf<br>
<b>Package:</b> LPFP-100 – 0.5mm pitch<br>

## Analog to Digital Converter
<b>Device:</b> AD7616<br>
<b>Manufacturer:</b> Analog Devices<br>
<b>Description:</b> 16-channel 16bit ±10V analog to digital converter.<br>
<b>Datasheet:</b> http://www.analog.com/media/en/technical-documentation/data-sheets/AD7616.pdf<br>
<b>Package:</b> LQFP-80 – 0.65mm pitch<br>
<b>Communication protocol:</b> SPI<br>
<b>Note:</b> The DAC, ADC and EEPROM share the same SPI port, so make sure CS of the other chips are HIGH before communicating.<br>
<b>Pins:</b><br>
|Function	|LCP1768 pin nr |
|---------------|---------------|
|MISO		|P1.23		|
|MOSI		|P1.24		|
|SCLK		|P1.20		|
|CS		|P3.25		|
|Busy		|P1.18		|
|Convst		|P1.19		|
|Reset		|P1.25		|

## Digital to Analog Converter
<b>Device:</b> LTC2666<br>
<b>Manufacturer:</b> Analog Devices<br>
<b>Description:</b> 8-channel 16bit ±10V digital to analog converter.<br>
<b>Datasheet:</b> http://www.analog.com/media/en/technical-documentation/data-sheets/2666fa.pdf<br>
<b>Package:</b> QFN-32<br>
<b>Communication protocol:</b> SPI<br>
<b>Note:</b> The DAC, ADC and EEPROM share the same SPI port, so make sure CS of the other chips are HIGH before communicating.<br>
<b>Pins:</b><br>
|Function	|LCP1768 pin nr |
|---------------|---------------|
|MISO		|P1.23		|
|MOSI		|P1.24		|
|SCLK		|P1.20		|
|CS		|P1.29		|
|TGP		|P1.28		|
|LDAC		|P0.0		|
|CLR		|P0.1		|
|OverTemp	|P0.10		|

## EEPROM
<b>Device:</b> AT25230B<br>
<b>Manufacturer:</b> Atmel/Microchip Technology<br>
<b>Description:</b> 32Kbit (4096 x 8, 16 Byte pages) SPI EEPROM for storing configuration data<br>
<b>Datasheet:</b> http://ww1.microchip.com/downloads/en/devicedoc/atmel-8535-seeprom-at25320b-640b-datasheet.pdf<br>
<b>Package:</b> SOIC-8 - 1.27mm pitch<br>
<b>Communication protocol:</b> SPI<br>
<b>Note:</b> The DAC, ADC and EEPROM share the same SPI port, so make sure CS of the other chips are HIGH before communicating.<br>
<b>Pins:</b><br>
|Function	|LCP1768 pin nr |
|---------------|---------------|
|MISO		|P1.23		|
|MOSI		|P1.24		|
|SCLK		|P1.20		|
|CS		|P3.69		|

## USB to UART converter
<b>Device:</b> FT232R<br>
<b>Manufacturer:</b> FTDI<br>
<b>Description:</b> USB to serial UART interface used for programming and communication with computers<br>
<b>Datasheet:</b> http://www.ftdichip.com/Support/Documents/DataSheets/ICs/DS_FT232R.pdf<br>
<b>Package:</b> SSOP-28<br>
<b>Pins:</b><br>
|Function	|LCP1768 pin nr |
|---------------|---------------|
|USB Tx		|P0.2		|
|USB Rx		|P0.3		|

## Voltage Regulator 5V
<b>Device:</b> TPS73201-EP<br>
<b>Manufacturer:</b> Texas Instruments<Br>
<b>Description:</b> Low dropout linear voltage regulator to convert VCC to 5V<br>
<b>Datasheet:</b> https://www.ti.com/lit/ds/symlink/tps73201-ep.pdf?ts=1595517058586<br>
<b>Package:</b> SOT-23-5<br>

## Voltage Regulator 3.3V
<b>Device:</b> LM1117-33<br>
<b>Manufacturer:</b> Texas Instruments<br>
<b>Description:</b> Linear voltage regulator to convert VCC to 3.3V<br>
<b>Datasheet:</b> http://www.ti.com/lit/ds/symlink/lm1117.pdf<br>
<b>Package:</b> SOT-223<br>

## Bipolar Voltage Regulator ±12V
<b>Device:</b> TPS7A39<br>
<b>Manufacturer:</b> Texas Instruments<br>
<b>Description:</b> Linear voltage regulator. Converts +15V and -15V to +12V and -12V, respectively<br>
<b>Datasheet:</b> http://www.ti.com/lit/ds/symlink/tps7a39.pdf<br>
<b>Package:</b> WSON-10<br>
