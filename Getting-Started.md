# Introduction

Since the SensiTHING 1.0 module does not have a hard power button, it is always in a sleep mode with low power consumption. To start the module, press the button for a long time (~3s). When the device turns on, you hear a short beep, and the red LED will start blinking short flashes at a frequency of 1Hz. The device turns off by the same long pressing of the button. After the SensiTHING 1.0 is turned on, the BLE module starts the advertising process, and it is ready to connect. Demo firmware supports connection to only one device.

There are two methods to connect to the SensiTHING module. You may use either of the following, however the first method has more features and documentation:
* The "SensiEDGE Demo" Windows application
* The SensiTHING Android App  
  

<p align="center">
   <img src="https://github.com/ArrowElectronics/SensiTHING/blob/master/images/SensiTHING_In_Advertisement_Mode.png" width="300"/>
   <br/>
   <b>Figure: SensiTHING 1.0 in advertisement mode</b>
</p>  


# Windows application "SensiEDGE Demo"   

Download and install the [SensiEDGE Demo](https://github.com/ArrowElectronics/SensiTHING/blob/master/Install/Setup%20Files/setup1.4.0.exe) application. 
 
Contact SensiEDGE support services for further information:  
kfeja@arroweurope.com.  
  
# Connecting to SensiTHING 1.0
1. Before turning on the sensor unit (SIBAS-WPR32) we recommend charging it following the [charging instructions](charging).
 
2. Connect the wireless charger board to a USB power source (i.e. a free USB port on your laptop). The USB cable is not included in the BOX.  
Six blue LEDs should light up on the periphery of the charger platform.
<p align="center">
   <img src="https://github.com/ArrowElectronics/SensiTHING/blob/master/images/SensiTHING_Six%20Blue%20LED.png" width="400">
   <br/>
   <b>Figure: Wireless Charger - Connected to Source</b>
</p>

3. Place the sensor unit (with its receiver coil at the bottom) on top of the wireless charger as shown on the picture. Charging Status LED (1 blue LED) on the sensor unit - while blinking slowly (approximately once per second) - indicate the correct position of the two coils and that the charging process has been started.

4. To activate the sensor unit, press and hold the button for 5 seconds until the Status LED lights up red.

5. Launch, by double-clicking on the icon, the “SensiEDGE Demo” application. By a default, the device has a Bluetooth name “SensiTHING1.0”. Status LED will change from RED to Green light that Indicate Connected to the APP.
 
<p align="center">
   <img src="https://github.com/ArrowElectronics/SensiTHING/blob/master/images/SensiTHING_in_SensiEDGE_Demo.png"/>
   <br/>
   <b>Figure: SensiTHING 1.0 in SensiEDGE Demo</b>
</p>

6. Click on the "S" icon next to the device name on the "Device Page" of the SensiEDGE Windows App to establish a Bluetooth connection. After a device connects to the SensiTHING sensor unit, the green LED blinks and the “SensiEDGE Demo” Windows App shows sensor information in the “Environment” mode.

<p align="center">
   <img src="https://github.com/ArrowElectronics/SensiTHING/blob/master/images/SensiTHING_In_Active_Mode.png" width="300"/>  
   <br/>
   <b>Figure: SensiTHING 1.0 in active mode</b>
</p> 

By default, only one sensor unit can be connected at any time to the SensiEDGE Windows App.  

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

(Note: To disconnect the Bluetooth connection, either close the App or turn off the SensiTHING module by pressing the button and holding for 3 sec.)  

# Firmware Updating  

The SensiTHING Development Kit ships pre-loaded with firmware, but can be updated, if desired, by following the [updating firmware](Updating-firmware) instructions.

# SensiTHING Android App

The SensiTHING Android App is a feature-reduced option in comparison to the Windows application "SensiEDGE Demo" and is offered as an option to demonstrate connectivity on a mobile device running the Android OS. It can be used to show data on a chart.

Download and install the [SensiEDGE Android App](https://github.com/ArrowElectronics/SensiTHING/blob/master/Install/Setup%20Files/sensors_dashboard-1.0.6-5-sensithing-debug.apk) application.