Simple calibration can be performed on both the analog inputs and outputs. <br>
Calibration has two main purposes:<br>
1. Removing an offset error (e.g. the analog input reads 1V when it should be 0V)
1. Scaling an input or output to convert units or fix a scaling error

Calibration follows the following formula:<br>
<b>result = Ax + B</b><br>
Where x is the original value (input read by ADC or output set by user), result is the resulting value (input returned to user or output set by DAC), and A and B are the calibration factors. The factors are floats.

## Setting up the Calibration
### Input Calibration
<b><i>To set the input calibration:</i><br>
	SET CAL AIch A B<br>

<b><i>To get the input calibration:</i><br>
	GET CAL AIch<br>
<b><i>The microcontroller will return:</i><br>
	CAL AIch A B<br>

<b>ch</b> is the channel <br>
<b>A</b> and <b>B</b> are the calibration values.

### Output Calibration
<b><i>To set the output calibration:</i><br>
	SET CAL AOch A B<br>

<b><i>To get the output calibration:</i><br>
	GET CAL AOch A B<br>
<b><i>The microcontroller will return:</i><br>
	CAL AOch A B<br>

<b>ch</b> is the channel <br>
<b>A</b> and <b>B</b> are the calibration values.

## Calibration procedure
To perform a calibration procedure, you need to gather known values. For example, if you use an analog input to measure the output of a current to voltage converter you need to either measure the current using a multimeter, rely on data found in the datasheet or manual of the converter or use some other method to find out the current.<br>
We'll be using analog input 0 for this example.<br>
1. Reset the calibration values to their default value: <b>SET CAL AI0 1 0</b>
2. Run a known current through the converter, or measure the current using a multimeter.
3. Write down both the current and the voltage that is read on the analog input: <b>GET POT AI0</b>
4. Repeat step 3 until you have measurements across the range of interest
5. Plot the values from the analog input against the current values
6. Find a linear trendline that goes through the points and find the equation for this trendline (in Excel after graphing the datapoints: right-click on one of the datapoints, click 'Add Trendline', in the 'Trendline Options' select 'Display Equation on chart')
7. You should now have an equation in the shape of <b>y = Ax + B</b>, for example: y = 245.3x - 37. You need to figure out if you need to invert the X and Y axis, as the result might be inverted. 
8. Set the new calibration values: <b>SET CAL AI0 245.3 -37</b>
9. Test the new calibration settings by repeating step 3 for a few values
10. (Optionally) Save the calibration settings to the EEPROM: <b>SET EEPROM SAVE</b>