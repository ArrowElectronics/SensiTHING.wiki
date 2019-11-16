# Introduction

It is possible to update the firmware of the SensiTHING 1.0 using the “Blue Gecko” application from Silicon Labs. The application is available for Android (https://play.google.com/store/apps/details?id=com.siliconlabs.bledemo&hl=en) and iOS (https://itunes.apple.com/us/app/silicon-labs-blue-gecko-wstk/id1030932759?mt=8).  
  
The original firmware for updating can be found on GitHub: **SensiTHING1.0.gbl** (https://github.com/SensiEDGE/SensiTHING1.0/tree/master/Firmware), or in the "**output_gbl**" directory in project folder, after build the project and running the file "**create_bl_files.bat**". (\SensiTHING1.0\Projects\SensiTHING1.0\output_gbl\application.gbl).  
  
The process of updating the standard for BLE devices from SiLabs can be found at the following link but a summary of the instructions are included below (https://www.silabs.com/community/wireless/bluetooth/knowledge-base.entry.html/2018/05/30/using_blue_geckoapp-88g7).   
1. Download Blue Gecko mobile app (Android / iOS).
2. Transfer the application.gbl file to your smartphone for the mobile app to find. 
  
    * Android users can use any transfer method e.g. Dropbox. Android users need to navigate to SiliconLabs_BGApp/OTAFiles directory in their phone's file system and create a new subfolder for storing the .gbl files. This is where the Blue Gecko App can find them. 
 
    * iOS users can upload the files to iCloud. The app will prompt to download the files from iCloud.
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

