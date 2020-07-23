EEPROM (electrically erasable programmable read-only memory) is a type of non-volatile memory, that in the ACB is used to store all the settings.
The ACB can take a ‘snapshot’ of all current settings, and apply these settings every time the ACB is powered up. So if, for instance, AO0 is at 10V at the moment the EEPROM is saved, AO0 will be 10V whenever you start up the ACB.

## Writing and Reading the EEPROM
<b><i>All settings can be saved to EEPROM using:</i><br>
	SET EEPROM SAVE<br>

<b><i>All settings can be reset to their EEPROM values using:</i><br>
GET EEPROM LOAD</b><br>

Saving and loading the EEPROM can take a few seconds. The ACB will return ‘OK\n’ once it is done.

Using the J1 jumper, the EEPROM can be bypassed, setting all the settings to their defaults. The jumper is only read during startup. Once the LED starts blinking you may insert the jumper again. The EEPROM can then be reset to defaults by sending ‘SET EEPROM SAVE’.

The default settings are:

| Setting  | Default |
| -------------         | -------------|
| Baud rate	        | 115200       |  
| Input span	        | ±10V         | 
| Input calibration	| a=1, b=1, c=0| 
| Input oversampling	| Off          |
| Output span	        | ±10V         | 
| Startup output	| 0V           | 
| Output calibration	| a=1, b=1, c=0| 
| Digital pins	        | Output, LOW  | 
| Analog Summing        | Off          |
| Multi update	        | Off          | 
| Emergency stop	| Off          | 
