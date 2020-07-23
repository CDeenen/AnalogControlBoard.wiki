Communication with the ACB is done through the micro USB port. The data sent and received are converted to and from UART using a FTDI FT232R converter. This means that a simple serial protocol can be used, either through LabView or, for example, a serial emulator. See the LabView section for more info on integrating the ACB in a LabView program. For the rest of this manual a serial emulator will be used. 

## First steps
1.	Install the FTDI drivers: https://www.ftdichip.com/Drivers/VCP.htm
2.	Install YAT. YAT (‘Yet Another Terminal’) is the recommended serial emulator (download here: https://sourceforge.net/projects/y-a-terminal/)
3.	Connect the ACB to your computer and apply power
4.	Open YAT and press the ‘Terminal settings’ button (‘Terminal’ => ‘Settings…’ or the button left of the green check button).<br>
-First, set the settings to ‘Defaults’<br>
-Serial Port: YAT should automatically identify the correct COM port, otherwise you can select in manually<br>
-Bits per Second (BAUD rate): 115200 by default<br>
-If you are not sure you can reset the EEPROM to defaults by bridging the EEPROM Clear jumper (J1)<br>
-Leave the rest as default
5.	In ‘Terminal Settings’ press ‘Text Settings’ and press defaults:<br>
-EOL sequence: <LF> (automatically adds ‘\n’ to each command)<br>
-Character Substitution: Upper Case<br>
6.	You should now be able to open the serial port by pressing the ‘Start terminal/Open port’ button. Test the connection by typing ‘VER’. You should get a response that shows the version number of the firmware. 
7.	Check if the firmware is up to date, otherwise update it as shown [here](https://github.com/CDeenen/AnalogControlBoard/wiki/Updating-the-Analog-Control-Board).

## Communication Protocol
The communication protocol between the computer and the ACB consists of strings consisting of multiple parts. The first part defines whether something has got to be set, or whether data is requested. This is determined by the ‘SET’ or ‘GET’ commands, respectively. This command is then followed by a command for further specification. This could be, for instance, DOUT, which will set or get the digital outputs, or POT, which will set or get the analog potentials. The rest of the string can vary, depending on the specific request. All characters must be capitals. The ‘\n’ termination character is always used to indicate the end of the string. Many terminal emulators can automatically add the termination character (in YAT go to ‘Terminal Settings’ => ‘Test Settings’ and select ‘EOL sequence: <LF>’).

For example, to set the digital output of pin D0 to low:<br>
	<b>SET DOUT D0 0\n</b><br>
To set it high:<br>
	<b>SET DOUT D0 1\n</b><br>
To get the potential at analog input 3:<br>
	<b>GET POT AI3\n</b><br>
To trigger the emergency stop when D1 goes high:<br>
	<b>SET ESTOP IN D1 1\n</b><br>

Whenever a command is sent to the ACB (as long as it ends with the termination character), the ACB returns something. When requesting data, the ACB will return said data. When setting data the ACB will return ‘OK\n’. When setting or requesting invalid data, the ACB will return an error.
The termination character will, in the rest of this document, not be added to the listed commands.

