# Introduction

It is possible to update the firmware of the SensiTHING 1.0 using the “Blue Gecko” application from Silicon Labs. The application is available for Android (https://play.google.com/store/apps/details?id=com.siliconlabs.bledemo&hl=en) and iOS (https://itunes.apple.com/us/app/silicon-labs-blue-gecko-wstk/id1030932759?mt=8).  
  
The original firmware for updating can be found on GitHub: **SensiTHING1.0.gbl** (https://github.com/SensiEDGE/SensiTHING1.0/tree/master/Firmware), or in the "**output_gbl**" directory in project folder, after build the project and running the file "**create_bl_files.bat**". (\SensiTHING1.0\Projects\SensiTHING1.0\output_gbl\application.gbl).  
  
The process of updating the standard for BLE devices from SiLabs can be found at the following link but a summary of the instructions are included below (https://www.silabs.com/community/wireless/bluetooth/knowledge-base.entry.html/2018/05/30/using_blue_geckoapp-88g7).   
1. Download Blue Gecko mobile app (Android / iOS).
2. Transfer the application.gbl file to your smartphone for the mobile app to find. 
  
   1. Android users can use any transfer method e.g. Dropbox. Android users need to navigate to SiliconLabs_BGApp/OTAFiles directory in their phone's file system and create a new subfolder for storing the .gbl files. This is where the Blue Gecko App can find them.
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



The source of the standard firmware can be downloaded from the GitHub repository:
https://github.com/SensiEDGE/SensiTHING1.0/tree/master/Firmware
  
The firmware can be downloaded to the SensiTHING 1.0 using the “Blue Gecko App” (see section [Firmware Updating](Getting-Started#Firmware-Updating) in [Getting Started](Getting-Started) page), but it is better and easier to use the J-Link  programmer, which also supports debugging. Figure below shows the SensiTHING 1.0 connected to the J-Link programmer.  
    

<p align="center">
   <img src="https://github.com/ArrowElectronics/SensiTHING/blob/master/images/SensiTHING_to_J-Link_Programmer.png"/>
   <br/>
   <b>Figure: The SensiTHING 1.0  connected to the J-Link programmer</b>
</p>  

# The Project Structure  

The SensiEdge Team used Simplicity Studio v4 for building the project, but a user is free to port the project to some other IDE. The project SensiTHING 1.0 is based on the demo project "SOC-Empty" from SiLabs.  

<p align="center">
   <img src="https://github.com/ArrowElectronics/SensiTHING/blob/master/images/SensiTHING-package-folder-structure.png"/>
   <br/><br/>
   <b>Figure: SensiTHING 1.0 package folder structure</b>
</p>  

- **\Projects\bootloader-storage-internal-single-512k:** bootloader project for demo application. This is the original bootloader from SiLabs for chips with flash size 512k.
- **\Projects\SensiTHING1.0:** contains project and user files.
- **\Wiki:** contains datasheets, schematic and other additional information.  

The project directory (**\Projects\SensiTHING1.0**) contains the file and folder structure created by the Simplicity Studio launcher. This directory also contains the folder "Libs," which contains the user project files.  

<p align="center">
   <img src="https://github.com/ArrowElectronics/SensiTHING/blob/master/images/SensiTHING-project-folder-structure.png"/>
   <br/><br/>
   <b>Figure: SensiTHING 1.0 project folder structure</b>
</p>  

The entry point of the application is in file \Projects\SensiTHING1.0\main.c. 
 
Contact SensiEDGE support services for further information:  
mailto: Support@SensiEDGE.com.  

# Software Dependencies  

The project was built using the development environment Simplicity Studio v4.  

Compiler: 
- GNU ARM v7.2.1  

Gecko SDK Suite:  
- Bluetooth 2.10.1.0, MCU 5.6.1.0, Micrium OS Kernel (v2.4.1)  

The user can change the used components to newer ones.  

To do this, click on the tab "Project -> Properties", open the tab "C/C++ Build -> Board/Part/SDK"  

To solve possible issues when migrating to newer versions of an SDK, please refer to the Silabs website.  

* Latest documentation: https://docs.silabs.com/bluetooth/latest/  

* Support: https://www.silabs.com/community/wireless/bluetooth/knowledge-base.entry  

# Disclaimers  

The proposed software is not intended for the final version of the product and is distributed as a demo. Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:  
1) Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.  
2) Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.  
3)  Neither the name of SensiEDGE nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.  

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.





 


 
  
