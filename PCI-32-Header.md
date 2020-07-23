The ACB has a PCI-32 connecting containing 12 digital pins (D16 - D27) and all required power connections. The purpose of the header is to be able to plug the ACB into a PCI-32 socket to easily integrate the ACB into a bigger project. All digital I/O and power connections on the PCI-32 socket are duplicated on a pin header. Some digital pins can be set to various functions. The use of some advanced functions are not enabled by default and need to be programmed by the user in the Mbed project, as noted by the 'Existing Functionality' column in the table below.

<b>Note: The SPI CS only needs to be used as CS when the microcontroller is used as SPI slave. If the microcontroller is the SPI master, any free pin can be used as CS.</b><br>
Besides the stated functions, all pins can act as general purpose in/outputs.

|Digital Pin nr	|PCI Pin nr	|Pin header nr	|Function		|Existing Functionality	|LCP1768 pin nr	|
|---------------|---------------|---------------|-----------------------|-----------------------|---------------|
|		|A1,B1		|NC		|			|			|		|
|D16		|A2		|20		|I2C SCL		|No			|P0.28		|
|D17		|B2		|19		|I2C SDA		|No			|P0.27		|
|D18		|A3		|18		|SPI CS/ MAT2[0]	|No			|P0.6		|
|D19		|B3		|17		|SPI SCK/ MAT2[1]	|No			|P0.7		|	
|D20		|A4		|16		|SPI MISO/ MAT2[2]	|No			|P0.8		|
|D21		|B4		|15		|SPI MOSI/ MAT2[3]	|No			|P0.9		|
|D22		|A5		|14		|GPIO only		|			|P1.15		|
|D23		|B5		|13		|GPIO only		|			|P1.14		|
|D24		|A6		|12		|GPIO only		|			|P1.17		|
|D25		|B6		|11		|GPIO only		|			|P1.16		|
|D26		|A7		|10		|UART Tx/PWM		|Yes			|P2.0		|
|D27		|B7		|9		|UART Rx/PWM		|Yes			|P2.1		|
|		|A8-B13		|NC		|			|			|		|
|		|A14		|7,8		|+15V			|			|		|
|		|B14		|5,6		|-15V			|			|		|
|		|A15,B15	|NC		|			|			|		|
|		|A16,B16	|3,4		|VCC			|			|		|
|		|A17,B17	|NC		|			|			|		|
|		|A18,B19	|1,2		|GND			|			|		|

