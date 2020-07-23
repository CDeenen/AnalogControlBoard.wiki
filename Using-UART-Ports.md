UART can be used to communicate with various external devices. There are two ways in which UART communication can be performed without changing the firmware:
1. Command mode: Messages can be sent from the USB port to an external device connected to a UART port
2. Passthrough mode: Messages received on one UART port are automatically transmitted to a specified other UART port. This allows the ACB to function as a UART hub.

# Setup
<b><i>To configure a UART port:</i><br>
	SET UART n e b d p s f r</b><br>
<b>n</b> is the UART port (1, 2 or 3)<br>
<b>e</b> is the enable bit (0 for ‘disable’, 1 for ‘enable’)<br>
<b>b</b> is the baud rate<br>
<b>d</b> is the number of data bits (usually 8)<br>
<b>p</b> is the parity (0 for ‘disable’, 1 for ‘even’, 2 for ‘odd’, 3 for ‘mark’ or 4 for ‘space’<br>
<b>s</b> are the stop bits (0, 1, 1.5 or 2)<br>
<b>f</b> is flow control (disabled, set to 0)<br>
<b>r</b> is the rate (in ms) at which the serial port should be checked for messages (lowering the rate will decrease the response time, but might drastically slow down the ACB. Set to 0 if the UART port will only send data).

# Normal Mode
<b><i>To send a message from the USB port to a UART port:</i><br>
	SET UART n MSG “[data]”</b><br>
<b>n</b> is the UART port<br>
<b>[data]</b> is the data to be sent.

To get messages from a UART port, passthrough should be used, with the USB port (UART0) as the target (see below).

# Passthrough Mode
Using passthrough you can send data from one UART port directly to another UART port, one UART port can pass data through to multiple other UART ports. All UART ports used for passthrough must be configured like a normal UART port first. Passthrough to-and-from the USB port is allowed with some restrictions. 4 passthrough modes are available: ‘manual’, ‘manual filtered’, ‘automatic’ and ‘automatic filtered’. Each UART port can send data to every other UART port, or the data can be used to control the ACB. When ‘ACB control’ is selected as target, any message sent over the UART port will be interpreted exactly like messages sent over the USB port, and thus can be used to control the ACB. More info on these modes can be found below.

<b><i>To enable passthrough:</i><br>
	SET UART n PASS m o d</b><br>
<b>n</b> is the UART port to pass from<br>
<b>o</b> are the output UART port(s), see the table below<br>
<b>m</b> is the mode<br>
<b>d</b> is the default target<br>

|<b>o</b>|Outputs		|
|-------|-----------------------|
|10000	|UART0 only		|
|01000	|UART1 only		|
|00100	|UART2 only		|
|00010	|UART3 only		|
|00001	|ACB control		|
|11000	|UART1 and UART2	|
|11100	|UART1, UART2 and UART3	|
|nnnnn	|Etc			|

|<b>m</b>|Mode			|
|-------|-----------------------|
|0	|Disabled		|
|1	|Manual			|
|2	|Manual filtered	|
|3	|Automatic		|
|4	|Automatic filtered	|

## Passthrough - Manual mode
Using ‘manual’ mode, each UART message that is passed through must start with a target: “PTn” where n is the target UART port. This allows a single UART port to send data to different UART ports. Using ‘manual’ mode, the data is sent through exactly as it is received, so “PTn” is included in the message.

## Passthrough - Manual filtered mode
‘Manual filtered’ mode is similar to ‘manual’ mode, except that “PTn” at the beginning of the message is filtered out. This is useful when external devices that do not expect such a begin are connected to the UART ports.

## Passthrough – Automatic mode
Using ‘automatic’ mode, the message does not have to start with a target, which is usually the case with external devices. The message is passed on to the target UART ports. Since a single UART port can receive messages from multiple UART ports, the ACB adds the source to the start of the message, resulting in a message starting with “PTn”, where n is the source UART port. ‘Automatic’ mode is not available for the USB port.

## Passthrough – Automatic filtered mode
‘Automatic filtered’ mode is similar to ‘automatic mode’, except that “PTn” at the beginning is not added to the message, resulting in a direct passthrough of the original message. ‘Automatic filtered’ mode is not available for the USB port.

## Passthrough – Default target
The default target is the UART port that any message that does not contain a target will be sent to. Setting a default target is optional. No target information will be added to the message by the ACB. This function is not applicable for ‘automatic filtered’ mode.

## Passthrough – Example
Let’s say we have 3 UART ports in use. UART1 is connected to a Bluetooth module, used to control the ACB and the 2 other external UART devices. UART2 and UART3 are connected to external devices for which we do not have any control over the message protocol. We set the mode of UART1 to ‘manual filtered’, which allows us to select the target UART port for each message, but the target part of the message (“PTn”) is not sent out to UART2 and UART3, because the connected devices would not be able to understand that part of the message. The outputs in this case would be UART2, UART3 and ‘ACB control’, so to set the port:<br>
	<b>SET UART 1 PASS 2 00111 4</b><br>
And we send data using:<br>
	<b>PTn “[data]”</b><br>
Where n is the target (2 for UART2, 3 for UART3 or 4 for ‘ACB control’). The target device will only receive whatever is replaced by [data].
Because ‘ACB control’ is the default target, any message sent without target data will automatically be used for ‘ACB control’. For example: to set the potential of AO1 on the ACB to 1, we simply send:<br>
	<b>SET POT AO1 1</b><br>
For UART2 and UART3 we set the passthrough mode to ‘automatic’, with UART1 as target and no default target:
	<b>SET UART 2 PASS 3 01000</b><br>
	<b>SET UART 3 PASS 3 01000</b><br>
Using this mode the message sent by these devices will be sent to the Bluetooth module, but because we want to know which device sent the message. If for example UART2 sends:<br>
	current position: 42.53<br>
The Bluetooth module will receive:<br>
	PT2 “current position: 42.53”<br>
UART3 can be set up in the same way as UART2. Because of the target part of the message, it is known which UART port has sent data to the Bluetooth module.
