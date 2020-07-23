The ACB has a GPIO (general purpose input/output) header containing 16 digital pins (D0 - D15) that can be set to various functions. The use of some advanced functions are not enabled by default and need to be programmed by the user in the Mbed project, as noted by the 'Existing Functionality' column in the table below.

<b>Note: The SPI CS only needs to be used as CS when the microcontroller is used as SPI slave. If the microcontroller is the SPI master, any free pin can be used as CS.</b>
Besides the stated functions, all pins can act as general purpose in/outputs.
|Digital Pin nr	|Function	                |Existing Functionality	|LCP1768 pin nr	|
|---------------|-------------------------------|-----------------------|---------------|
|D0	        |USB D+	                        |No			|P0.29		|
|D1	        |USB D-	                        |No			|P0.30		|
|D2	        |PWM	                        |Yes			|P2.2		|
|D3	        |PWM	                        |Yes			|P2.3		|
|D4	        |PWM	                        |Yes			|P2.4		|
|D5	        |PWM	                        |Yes			|P2.5		|
|D6	        |UART Tx	                |Yes			|P2.8		|
|D7	        |UART Rx	                |Yes			|P2.9		|
|D8	        |SPI CS/ SSP CS/ UART Rx	|SPI/SSP: No, UART: Yes	|P0.16		|
|D9	        |SPI SCK/ SSP SCK/ UART Tx	|SPI/SSP: No, UART: Yes	|P0.15		|
|D10	        |SPI MISO/ SSP MISO	        |No			|P0.17		|
|D11	        |SPI MOSI/ SSP MOSI	        |No			|P0.18		|
|D12	        |Interrupt	                |No			|P2.11		|
|D13	        |Interrupt	                |No			|P2.12		|
|D14	        |I2C SDA/ UART Tx/ CAN RD	|I2C/CAN: No, UART: Yes	|P0.0		|
|D15	        |I2C SCL/ UART Rx/ CAN TD	|I2C/CAN: No, UART: Yes	|P0.1		|
