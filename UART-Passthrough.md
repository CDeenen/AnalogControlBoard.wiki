The ACB has multiple UART ports besides the USB port that can be used to communicate with other devices, or a different UART port can be used to control the ACB. For independent operation the firmware must be modified, but when an external controller is used (such as a computer with LabView), the ACB can be set up as a UART hub, where commands sent to the ACB can be passed through to a different UART port.
There are 3 independent UART ports (besides the USB port) on the ACB:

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

Note that UART1 can only be accessed from D6/D7 when the firmware is modified, pins D26/D27 are selected by default.

# Setup
<b><i>To set UART passthrough:</i><br>
	SET PT n e b l p s m c</b><br>
<b>n</b> is the UART port (1, 2 or 3)<br>
<b>e</b> is the enable bit (0 for ‘disable’, 1 for ‘enable’)<br>
<b>b</b> is the baud rate<br>
<b>l</b> is the number of data bits (usually 8)<br>
<b>p</b> is the parity (0 for ‘disable’, 1 for ‘even’, 2 for ‘odd’, 3 for ‘mark’ or 4 for ‘space’<br>
<b>s</b> are the stop bits (1 or 2)<br>
<b>m</b> is the newline character (n = none, NL = '\n', CR = '\r')
<b>c</b> sets whether the UART port can be used to control the ACB (0 = off, 1 = on)

Whenever a command is passed through by the ACB, the newline character is automatically appended to the message, this character should not be added to the command that is being sent to the ACB.<br>
The <b>c</b> setting, allows the chosen UART port to control the ACB. This means that any command sent over that port that is not identified as a passthrough message will be processed as if the command was sent over the USB port.<br>
For more info on the other UART settings: https://en.wikipedia.org/wiki/Serial_port.