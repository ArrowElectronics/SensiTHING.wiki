# Introduction

Since the SensiTHING 1.0 module does not have a hard power button, it is always in a sleep mode with low power consumption. To start the module, press the button for a long time (~3s). When the device turns on, you hear a short beep, and the red LED will start blinking short flashes at a frequency of 1Hz. The device turns off by the same long pressing of the button. After the SensiTHING 1.0 is turned on, the BLE module starts the advertising process, and it is ready to connect. Demo firmware supports connection to only one device.  
  

<p align="center">
   <img src="https://github.com/ArrowElectronics/SensiTHING/blob/master/images/SensiTHING_In_Advertisement_Mode.png" width="300"/>
   <br/>
   <b>Figure: SensiTHING 1.0 in advertisement mode</b>
</p>  


# Windows application "SensiEDGE Demo"   

Download and install the [SensiEDGE Demo](https://drive.google.com/file/d/1B-s9OgOoMGWN1LJbVlrgVQ8l0InYyNJF/view?usp=sharing) application. 
 
Contact SensiEDGE support services for further information:  
Support@SensiEDGE.com.  
  
# Connecting to SensiTHING 1.0
1. Before turning on the sensor unit (SIBAS-WPR32) we recommend charging it using the wireless charger board (SIRWPT-A48).
Approximate charging times from a fully discharged state to the following levels are listed below.

| % Charged | Charging Time |
| :-------- | :------------ |
| 20% | 40 Minutes |
| 50% | 1 Hour 40 minutes |
| 70% | 2 Hours 20 minutes |
| 100% | - |
 
2. Connect the wireless charger board to a USB power source (i.e. a free USB port on your laptop). The USB cable is not included in the BOX. 
Six blue LEDs should light up on the periphery of the charger platform.
<img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/TBD.png" width="200">

3. Place the sensor unit (with its receiver coil at the bottom) on top of the wireless charger as shown on the picture. Charging Status LED (1 blue LED) on the sensor unit - while blinking slowly (approximately once per second) - indicate the correct position of the two coils and that the charging process has been started.

4. To activate the sensor unit, press and hold the button for 5 seconds until the Status LED lights up red.

5. Launch, by double-click on the icon, the “SensiEDGE Demo” application. By a default, the device has a Bluetooth name “SensiTHING1.0”. Status LED will change from RED to Green light that Indicate Connected to the APP.
Figure 4 - SensiTHING 1.0 in “SensiEDGE Demo”
 
<img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/TBD.png" width="200">

After a device connects to the SensiTHING sensor unit, the green LED blinks and the “SensiEDGE Demo” Windows App shows sensor information in the “Environment” mode.

<img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/TBD.png" width="200">  

By a default, the device has a Bluetooth name "SensiTHING1.0".  
  
<img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/TBD.png" width="200">

<p align="center">
   <img src="https://github.com/ArrowElectronics/SensiTHING/blob/master/images/SensiTHING_in_SensiEDGE_Demo.png"/>
   <br/>
   <b>Figure: SensiTHING 1.0 in SensiEDGE Demo</b>
</p>  

 
After a device connects to SensiTHING, the green led blinks and the "**SensiEDGE Demo**" shows Environment sensors information. 


<p align="center">
   <img src="https://github.com/ArrowElectronics/SensiTHING/blob/master/images/SensiTHING_In_Active_Mode.png" width="300"/>  
   <br/>
   <b>Figure: SensiTHING 1.0 in active mode</b>
</p> 


<p align="center"> 
   <img src="https://github.com/ArrowElectronics/SensiTHING/blob/master/images/Environment_sensor_information_in_SensiEDGE_Demo.png"/>
   <br/>
   <b>Figure: Environment sensor information in SensiEDGE Demo</b>
</p>  

# SensiTHING Standard Modes  

By default, the SensiTHING 1.0 has five available working modes. Note that additional modes may be shown in the “SensiEDGE Demo” but only the following modes are enabled:  
  
   1. Environment
   2. Accelerometer  
   3. LED state  
   4. Battery status  
   5. Smoke sensor  
  
<p align="center">
   <img src="https://github.com/ArrowElectronics/SensiTHING/blob/master/images/Available_modes_SensiTHING.png"/>
   <br/>
   <b>Figure: Available modes of SensiTHING 1.0</b>
</p>  

# Charging  

The SensiTHING 1.0 device is powered by a Li-Ion battery with a capacity of 100 mAh. The battery is charged using the wireless charger. Connect the wireless charger to a 5V power source (USB port PC) using a micro USB cable. Place the SensiTHING 1.0 module on top of the wireless charger.  

While charging, the status is displayed on the blue LEDs:  

- Slow blinking (0.8s) - charging in progress.  
- Fast blinking (0.3s) - charging error.  
- Lit constantly - charging is complete.  
  
  
<p align="center">
   <img src="https://github.com/ArrowElectronics/SensiTHING/blob/master/images/SensiTHING_using_wireless_charger.png" width="500"/>  
   <br/>
   <b>Figure: Charging SensiTHING 1.0 using wireless charger</b>
</p>  


# Firmware Updating  

The SensiTHING Development Kit ships pre-loaded with firmware, but can be updated, if desired, by following the [updating firmware](Updating-firmware) instructions.