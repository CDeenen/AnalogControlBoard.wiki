## SSP
SSP (Synchronous Serial Port) allows communication between the ACB and an external device through 3 serial protocols: SPI, 4-wire SSI and Microwire.

On the GPIO header:
|Digital Pin nr	|Function	|LCP1768 pin nr	|
|---------------|---------------|---------------|
|D8		|SSP CS		|P0.16		|
|D9 		|SSP SCK	|P0.15		|
|D10		|SSP MISO	|P0.17		|
|D11		|SSP MOSI	|P0.18		|

## SPI
SPI (Serial Peripheral Interface) allows high speed communication between the ACB and an external device through the two SPI busses. The two busses are independent from each other, and can operate at the same time. The maximum frequency is 48 MHz. Note that the SPI port on the GPIO header is part of the SSP port.

On the GPIO header:
|Digital Pin nr	|Function	|LCP1768 pin nr	|
|---------------|---------------|---------------|
|D8		|SPI CS		|P0.16		|
|D9 		|SPI SCK	|P0.15		|
|D10		|SPI MISO	|P0.17		|
|D11		|SPI MOSI	|P0.18		|

On the PCI slot and corresponding header:
|Digital Pin nr	|PCI Pin nr	|Pin header nr	|Function	|LCP1768 pin nr	|
|---------------|---------------|---------------|---------------|---------------|
|D18		|A3		|18		|SPI CS		|P0.6		|
|D19		|B3		|17		|SPI SCK	|P0.7		|
|D20		|A4		|16		|SPI MISO	|P0.8		|
|D21		|B4		|15		|SPI MOSI	|P0.9		|

The SPI CS only needs to be used as CS when the ACB is used as SPI slave. If the microcontroller is the SPI master, any free pin can be used as CS.

## I2C
Two independent I2C (Inter-Integrated Circuit) busses are available that can operate at the same time. The maximum frequency is 1 MHz.

On the GPIO header:
|Digital Pin nr	|Function	|LCP1768 pin nr	|
|---------------|---------------|---------------|
|D14		|I2C SDA	|P0.0		|
|D15		|I2C SCL	|P0.1		|

On the PCI slot and corresponding header:
|Digital Pin nr	|PCI Pin nr	|Pin header nr	|Function	|LCP1768 pin nr	|
|---------------|---------------|---------------|---------------|---------------|
|D16		|A2		|20		|I2C SCL	|P0.28		|
|D17 		|B2		|19		|I2C SDA	|P0.27		|

## UART
Four independent UART (Universal Asynchronous Receiver-Transmitter) ports are available. D8/D9 and D26/D27 share the same UART port and cannot be used independently. UART0 is the USB port, which is reserved for the communication to the ACB, therefore it is not accessible for other purposes.

On the GPIO header:
|Digital Pin nr	|Function	|LCP1768 pin nr	|
|---------------|---------------|---------------|
|D6		|UART2 Tx	|P2.8		|
|D7		|UART2 Rx	|P2.9		|

|Digital Pin nr	|Function	|LCP1768 pin nr	|
|---------------|---------------|---------------|
|D8		|UART1 Rx	|P0.16		|
|D9		|UART1 Tx	|P0.15		|

|Digital Pin nr	|Function	|LCP1768 pin nr	|
|---------------|---------------|---------------|
|D14		|UART3 Tx	|P0.0 		|
|D15		|UART3 Rx	|P0.1		|

On the PCI slot and corresponding header:
|Digital Pin nr	|PCI Pin nr	|Pin header nr	|Function	|LCP1768 pin nr	|
|---------------|---------------|---------------|---------------|---------------|
|D26		|A7		|10		|UART1 Tx	|P2.0		|
|D27		|B7		|9		|UART1 Rx	|P2.1		|

## CAN bus
A CAN (Controller Area Network) bus is available on the ACB.

On the GPIO header:
|Digital Pin nr	|Function	|LCP1768 pin nr	|
|---------------|---------------|---------------|
|D14		|CAN RD		|P0.0 		|
|D15		|CAN TD		|P0.1		|

## USB Device/Host
Besides the main USB connection that is used for communication with the PC, a second USB connection can be added. This allows the microcontroller to either act as a device or a host. Example applications are: Adding mass storage (USB stick/external HDD) for data logging, adding human interface devices (keyboard, mouse, etc) or controlling an external USB device. Additional hardware is needed to use the USB port. More info can be found on:<br>
USB device: https://os.mbed.com/handbook/USBDevice<br>
USB host: https://os.mbed.com/handbook/USBHost<br>

The USB pins on the GPIO header are:<br>
|Digital Pin nr	|Function	|LCP1768 pin nr	|
|---------------|---------------|---------------|
|D0		|USB D+		|P0.29		|
|D1		|USB D-		|P0.30		|

## Ethernet
An ethernet connection can be added to the microcontroller to allow communication over LAN or the internet. An ethernet port can be added through the ethernet header.<br>
More info can be found on: https://os.mbed.com/handbook/Ethernet-Interface<br>

The corresponding pins are:<br>
|Digital Pin nr	|Pin header nr	|Function	|LCP1768 pin nr |
|---------------|---------------|---------------|---------------|
|D28		|4		|Ethernet TxD0	|P1.0		|
|D29		|3		|Ethernet TxD1	|P1.1		|
|D30		|2		|Ethernet RxD0	|P1.9		|
|D31		|1		|Ethernet RxD1	|P1.10		|

