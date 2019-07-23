# Introduction

The source of the standard firmware can be downloaded from the GitHub repository:
https://github.com/SensiEDGE/SensiTHING1.0/tree/master/Firmware
  
The firmware can be downloaded to the SensiTHING 1.0 using the “Blue Gecko App” (see section **[Firmware Updating](Getting-Started#Firmware-Updating)** in **[Getting Started](Getting-Started)** page), but it is better and easier to use the J-Link  programmer, which also supports debugging. Figure below shows the SensiTHING 1.0 connected to the J-Link programmer.  
    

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

## Disclaimers  

The proposed software is not intended for the final version of the product and is distributed as a demo. Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:  
1) Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.  
2) Redistributions in binary form must reproduce the above copyright notice, This list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.  
3)  Neither the name of SensiEDGE nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.  

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.





 


 
  
