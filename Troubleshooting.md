|Category	|Issue			|Possible Causes		|Possible Solutions|
|---------------|-----------------------|-------------------------------|------------------|
|<b>Generic	|LED D2 doesn’t blink	|No power			|Supply power								|
|		|			|ACB has locked up		|Press the Reset switch 					 	|
|		|			|Incorrect/corrupt/no firmware	|(Re)install firmware							|
|<b>Communication</b>|ACB doesn’t respond|Generic/power issue		|See above								|
|		|			|ACB not connected properly	|Check connections							|
|		|			|Incorrect baud rate		|Check the baud rate, or reset to defaults using J1			|
|		|			|Incorrect termination character|Set the termination character to '\n'					|
|		|Slow response		|Baud rate too low		|Increase the baud rate							|
|		|			|Too much activity		|The ACB can’t keep up, decrease what you want to do with the ACB	|
|		|Intermittent response	|Baud rate too high		|Lower the baud rate							|
|		|			|Electrical noise		|Shield the ACB and wires						|
|		|Constant error messages|Not capitalized		|All communication must be capitalized					|
|		|			|Bug				|Try adding a space after the command					|
|<b>Analog inputs</b>|Incorrect input value|Calibration values wrong	|Set the calibration values						|
|		|			|Input is outside span range	|Set input span/lower voltage on input using voltage divider or amplifier|
|<b>Analog outputs</b>|Incorrect output value|Calibration values wrong	|Set the calibration values						|
|		|			|Output is outside span range	|Set output span or amplify the output					|
|<b>Digital in/outputs</b>	|		|				|						|		
