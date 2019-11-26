# **SensiTHING: Environmental Monitoring Module with Wireless Charging Capability**

# Introduction
SensiTHING is an Arm®-based high-performance System on Module (SoM) ideal for environmental sensing applications. SensiTHING features pre-certified Bluetooth® Low Energy (BLE) 5.0 connectivity and wireless charging technology. It features an array of sensors including accelerometer, temperature, smoke detection, and more.

### Product Photo
![](https://github.com/ArrowElectronics/SensiTHING/blob/master/images/SensiTHING_Product_Image.jpg)  

### Block Diagram  
![](https://github.com/ArrowElectronics/SensiTHING/blob/master/images/SensiThing_BlockDiagram.jpg)
Also see an additional [detailed block diagram](SensiTHING-1.0-Module-Detailed-Block-Diagram)  
 
 
### SensiTHING module LED Description  

The SensiTHING module has two LEDs: a bicolor red/green Status LED, and a blue Charging LED. The table below describes the behavior.

<table>
  <tr>
    <th> &nbsp; </th>
    <th colspan="2">Status LED</th>
    <th>Charging LED</th>
  </tr>
  <tr>
    <td>&nbsp;</td>
    <td><b>Red</b></td>
    <td><b>Green</b></td>
    <td><b>Blue</b></td>
  </tr>
  <tr>
    <td>Device OFF</td>
    <td>off</td>
    <td>off</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Device ON, not connected to the app</td>
    <td>blink</td>
    <td>off</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Device ON, connected to the app</td>
    <td>off</td>
    <td>blink</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>App control LED State On</td>
    <td>on</td>
    <td>blink</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>App control LED State Off</td>
    <td>off</td>
    <td>blink</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>SensiTHING charging, correctly placed on the charger</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>slow blink 0.8s</td>
  </tr>
  <tr>
    <td>SensiTHING is not placed correctly on the charger, please reposition!</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>fast blink 0.3s</td>
  </tr>
<tr>
    <td>SensiTHING charging is complete</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>lit constantly</td>
  </tr>
</table> 

  
### Further Details
See [product brief](../blob/master/board_design/SensiThing_PB.pdf) for a summary of product features and benefits.

### Featured Products  
[Analog Devices' LTC4124](https://www.arrow.com/en/products/search?cat=&q=LTC4124&r=true): Wireless power receiver and 400mA buck battery charger  
[Analog Devices' ADPD188BI](https://www.arrow.com/en/products/search?cat=&q=ADPD188BI&r=true): Optical module for smoke detection which includes two LEDs, photodiode, and Analog Front-End (AFE) integrated together in a single package  
[Analog Devices' ADXL362](https://www.arrow.com/en/products/search?q=ADXL362&cat=&r=true&promoGroupLevel=main&filters=Manufacturer_name:Analog%20Devices;): Low-power 3-axis accelerometer  
[Analog Devices' ADT7420](https://www.arrow.com/en/products/search?q=ADT7420&cat=&r=true&promoGroupLevel=man&filters=Manufacturer_name:Analog%20Devices;): ±0.25°C accurate temperature sensor  
[ Silicon Labs' BGM13P](https://www.arrow.com/en/products/search?cat=&q=BGM13P&r=true): Blue Gecko Bluetooth® 5.0 LE and Bluetooth Mesh Module  
[Silicon Labs' Si7006-A20](https://www.arrow.com/en/products/search?cat=&q=Si7006-A20&r=true): Humidity sensor  

# SensiTHING Development Kit  
Find information about the SensiTHING Development Kit [here](SensiTHING-Development-Kit)


