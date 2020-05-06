[![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CEYEK69ZYG69S&source=url)<br/><br/>


## ❗️❗️❗️**Order PCBs from PCBWay and You will get [5$ DISCOUNT](https://www.pcbway.com/setinvite.aspx?inviteid=354368) using this link! 10pcs for 2$ only** ❗️❗️❗️


## Tools

Since these projects are involve some **soldering** I highly recommend to buy a soldering iron before starting assemble it! Personally I'm using a [10$ one](https://s.click.aliexpress.com/e/_dYdgx8W) from Aliexpress, but since I have to solder SMD parts for the PCBs I've ordered a Soldering station like in the picture 😄 

[Soldering Iron](https://s.click.aliexpress.com/e/_dYdgx8W)<br/>
[Soldering Station 1](https://s.click.aliexpress.com/e/_dXBqt1n)<br/>
[Soldering Station 2](https://s.click.aliexpress.com/e/_dVWOGmN)<br/>
[Hot Air Soldering Gun](https://s.click.aliexpress.com/e/_dSfhnwg)<br/>

![](https://github.com/HomeKidd/Homekit-WS2812B-controller/raw/master/Images/H4c054335da7d4a5a8981a0c703e1d062l.jpg_350x350.jpg)

## v2.x.x PCB

New version on PCB has connectors for SSD1306 OLED screen, SHT3X sensor, AMS IAQ-Core C air quality sensor and all the necessary parts. The PCB has 48x48mm dimensions and an USB connection for power.

[ESP12F/E](http://s.click.aliexpress.com/e/tYpdwzsk)<br/>
[AMS iAQ Core-C](http://s.click.aliexpress.com/e/KJ7eKX6s)<br/>
[SHT3X sensors](http://s.click.aliexpress.com/e/qAfJeXuk)<br/>
[1.3” 128x64 SSD1306 OLED display](https://s.click.aliexpress.com/e/_d7Bj0V3)<br/>
[SMD 0805 resistors](http://s.click.aliexpress.com/e/4hCSevX6)<br/>
[SMD 0805 capacitors](http://s.click.aliexpress.com/e/4gOb5eGu)<br/>
[AMS1117-3.3](http://s.click.aliexpress.com/e/25h0rqkC)<br/>
[4.5x4.5 button](http://s.click.aliexpress.com/e/_sf0SIO)<br/>
[2.54mm header](http://s.click.aliexpress.com/e/NN7BW6q4)<br/>
[microUSB 5.9mm 5P](http://s.click.aliexpress.com/e/_rxdiYi)<br/>
[2.54mm 90 degree female header](http://s.click.aliexpress.com/e/_s4xNOs)<br/>


**You can download the PCB Gerber files from [here](https://github.com/HomeKidd/ESP8266-HomeKit-Air-Quality-Sensor-Elgato-Eve-Room/raw/master/images/HomeKid_AirQuality_v1.0.4.zip).**

<img border="0" alt="" src="https://github.com/HomeKidd/ESP8266-HomeKit-Air-Quality-Sensor/raw/master/images/pcb_front.png" width="350">
<img border="0" alt="" src="https://github.com/HomeKidd/ESP8266-HomeKit-Air-Quality-Sensor/raw/master/images/pcb_back.png" width="350">


|  Prefix |     Value     |    Package    |
|  -------------  |  -------------  |  -------------  |
|  R1  |  10K Ω   |  SMD 0805   |
|  R2   |  10K Ω   |  SMD 0805   |
|  R3   |  4.7K Ω   |  SMD 0805   |
| R4   |  4.7K Ω   |  SMD 0805   |
|  C1   | 100nF   |  SMD 0805   |
|  C2   |  10uF   |  SMD 0805   |
|  C3   |  10uF   |  SMD 0805   |
|  C4   |  100nF   |  SMD 0805   |
|  U1   |  AMS1117-3.3   |  SOT223   |
|  S2   |  AMS iAQ Core C   |  -  |
|  -   |  SSD1306 OLED   |  1.3" I2C bus 128x64px  |
|  Reset   |  90 degree Tactile Button   |  4.5x4.5x7mm |
|  Serial   |  2.54mm 4P header   | (optional)   |
|  USB   |  microUSB female connector  | microUSB-5P-5.9-M   |
|  -   |  SHT3X connector  | 90 degree 4P 2.54mm header   |

## Parts needed for PCB v1.x.x

[ESP12F/E](http://s.click.aliexpress.com/e/tYpdwzsk)<br/>
[AMS iAQ Core-C](http://s.click.aliexpress.com/e/KJ7eKX6s)<br/>
[DHT22 or AM2302](http://s.click.aliexpress.com/e/bfv69KpK)<br/>
[SMD 0805 resistors](http://s.click.aliexpress.com/e/4hCSevX6)<br/>
[SMD 0805 capacitors](http://s.click.aliexpress.com/e/4gOb5eGu)<br/>
[AMS1117-3.3](http://s.click.aliexpress.com/e/25h0rqkC)<br/>
[SS14 diode](http://s.click.aliexpress.com/e/Mi1dYwiy)<br/>
[SMD button](http://s.click.aliexpress.com/e/D7USits8)<br/>
[2.54mm header](http://s.click.aliexpress.com/e/NN7BW6q4)<br/>

I've designed a simple PCB for a 3D printable case. The design isn't the smallest one, but for reason: ESP8266 may heat up enough for distracting the DHT22's temperature measurement! 

**You can download the PCB Gerber files from [here](https://github.com/HomeKidd/ESP8266-HomeKit-Air-Quality-Sensor/raw/master/images/IAQ_PCB_v1.0_20190926153259.zip).**


|  Prefix |     Value     |    Package    |
|  -------------  |  -------------  |  -------------  |
|  R1  |  10K Ω   |  SMD 0805   |
|  R2   |  10K Ω   |  SMD 0805   |
|  R3   |  4.7K Ω   |  SMD 0805   |
| R4   |  10K Ω   |  SMD 0805   |
| R5   |  10K Ω   |  SMD 0805   |
|  C1   | 100nF   |  SMD 0805   |
|  C2   |  10uF   |  SMD 0805   |
|  C3   |  10uF   |  SMD 0805   |
|  C4   |  100nF   |  SMD 0805   |
|  C5   | 100nF   |  SMD 0805   |
|  D1   | SS14   |  SOD123   |
|  U1   |  AMS1117-3.3   |  SOT223   |
|  Reset   |  Tactile 90 degree button   |  SMD 3x6x3.5mm   |
|  Serial   |  2.54mm 4P header   | (optional)   |
|  H1   |  5V power   | old microUSB female cable   |

<img border="0" alt="" src="https://github.com/HomeKidd/ESP8266-HomeKit-Air-Quality-Sensor/raw/master/images/iaq_pcb.png" width="500"></br>

------

[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CEYEK69ZYG69S&source=url)