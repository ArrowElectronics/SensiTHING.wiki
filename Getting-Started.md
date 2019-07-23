# Introduction

Since the SensiTHING 1.0 module does not have a hard power button, it is always in a sleep mode with low power consumption. To start the module, press the button for a long time (~3s). When the device turns on, you hear a short beep, and the red LED will start blinking short flashes at a frequency of 1Hz. The device turns off by the same long pressing of the button. After the SensiTHING 1.0 is turned on, the BLE module starts the advertising process, and it is ready to connect. Demo firmware supports connection to only one device.  
  

<p align="center">
   <img src="https://github.com/ArrowElectronics/SensiTHING/blob/master/images/SensiTHING_In_Advertisement_Mode.png" width="300"/>
   <br/>
   <b>Figure: SensiTHING 1.0 in advertisement mode</b>
</p>  


# Windows application "SensiEDGE Demo"   

For working with SensiTHING 1.0, the [SensiEDGE Demo](https://drive.google.com/file/d/1B-s9OgOoMGWN1LJbVlrgVQ8l0InYyNJF/view?usp=sharing) application can be used. 
 
Contact SensiEDGE support services for further information:  
mailto: Support@SensiEDGE.com.  
  
# Connecting to SensiTHING 1.0  

By a default, the device has a Bluetooth name "SensiTHING1.0".  
  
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

By default, the SensiTHING 1.0 has 5 available working modes:  
  
   1. Environmental  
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

It is possible to update the firmware of the SensiTHING 1.0 using the “Blue Gecko” application from Silicon Labs. The application is available for Android (https://play.google.com/store/apps/details?id=com.siliconlabs.bledemo&hl=en) and iOS (https://itunes.apple.com/us/app/silicon-labs-blue-gecko-wstk/id1030932759?mt=8).  
  
The original firmware for updating can be found on GitHub: **SensiTHING1.0.gbl** (https://github.com/SensiEDGE/SensiTHING1.0/tree/master/Firmware), or in the "**output_gbl**" directory in project folder, after build the project and running the file "**create_bl_files.bat**". (\SensiTHING1.0\Projects\SensiTHING1.0\output_gbl\application.gbl).  
  
The process of updating the standard for BLE devices from SiLabs can be found at the following link but a summary of the instructions are included below (https://www.silabs.com/community/wireless/bluetooth/knowledge-base.entry.html/2018/05/30/using_blue_geckoapp-88g7).   
1. Download Blue Gecko mobile app (Android / iOS).
2. Transfer the application.gbl file to your smartphone for the mobile app to find. 
  
    a. Android users can use any transfer method e.g. Dropbox. Android users need to navigate to SiliconLabs_BGApp/OTAFiles directory in their phone's file system and create a new subfolder for storing the .gbl files. This is where the Blue Gecko App can find them. 
  
    b. iOS users can upload the files to iCloud. The app will prompt to download the files from iCloud.
3. Launch the Blue Gecko mobile app. 
  
    **In the Blue Gecko App.**
4. Go to Bluetooth Browser and find and connect to your device (default name "SensiTHING1.0").
5. Open the pop-up menu in the upper right corner and select OTA.
6. Select Partial OTA and look for your newly created folder in the Folder dropdown menu. iOS users can select from iCloud at this stage.
7. Once you have selected the folder, you can select your .gbl image from the App dropdown. Use the application.gbl image.
8. Finally, press OTA and your upgrade should start.  
  
<p align="center">
   <img src="https://github.com/ArrowElectronics/SensiTHING/blob/master/images/Firmware-Updating.png"/>
   <br/>
   <b>Figure: Updating SensiTHING 1.0 firmware</b>
</p>  

