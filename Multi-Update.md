An automatic update can be set up that will automatically send certain information at a regular interval. Analog and digital inputs channels can individually be added to the multi update.

## General
### Enable
<b><i>The automatic update can be turned on or off using:</i><br>
 SET MULTI EN n</b><br>

<b><i>The enable state of the automatic update can be received using:</i><br>
	GET MULTI EN</b><br>
<b><i>The microcontroller will return:</i><br>
	MULTI n</b><br>
<b>n</b>=1 turns updating on and <b>n=0</b> turns it off.

### Update Period
<b><i>The update period is set using:</i><br>
	SET MULTI TIMER n</b><br>

<b><i>To get the update period:</i><br>
	GET MULTI TIMER</b><br>
<b><i>The microcontroller will return:</i><br>
	MULTI TIMER n</b><br>
<b>n</b> is the update interval in ms. 
<br>Please note that a short update interval might slow down the ACB drastically, so use with caution.

## Adding Inputs and Outputs
### Digital
<b><i>To add a digital input or output to the auto update:</i><br>
 SET MULTI Dn m</b><br>

<b>n</b> is the digital pin

### Analog
<b><i>To add an analog input to the auto update:</i><br>
	<b>SET MULTI AIn m</b><br>

<b><i>To add an analog output to the auto update:</i><br>
	SET MULTI AOn m</b><br>
<b>n</b> is the analog channel
<b>m</b> = 1 enables and <b>m</b> = 0 disables the selection.

### Get All Enabled In and Outputs
<b><i>To get the inputs and outputs that are enabled:</i><br>
	GET MULTI SEL</b><br>
<b><i>The microcontroller will return:</i><br>
	MULTI SEL nnn</b><br>
<b>nnn</b> is a comma-separated list of the enabled settings. <br>
For example, if AI2, AI9, D2 and D15 are enabled the controller will return: <b>MULTI SEL AI2,AI9,D2,D15,</b>
