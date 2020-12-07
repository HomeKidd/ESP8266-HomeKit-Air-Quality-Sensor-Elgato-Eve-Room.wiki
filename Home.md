# Welcome to the ESP8266  HomeKit Air Quality Sensor wiki!

[![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CEYEK69ZYG69S&source=url)<br/>

[![Instagram URL](https://img.shields.io/twitter/url/https/www.instagram.com/homekidd?label=Follow&logo=instagram&style=social)](https://www.instagram.com/homekidd) [![FaceBook URL](https://img.shields.io/twitter/url/https/www.facebook.com/HomeKiid?label=Like&logo=facebook&style=social)](https://www.facebook.com/HomeKiid) [![YouTube URL](https://img.shields.io/twitter/url/https/www.youtube.com/channel/UCkqC_6j1uyYVv7SO3jPe7KA?label=Follow&logo=youtube&style=social)](https://www.youtube.com/channel/UCkqC_6j1uyYVv7SO3jPe7KA)

------

<a href="https://s.click.aliexpress.com/e/_sgSZGX?bz=725*90" target="_parent"><img width="725" height="90" src="//ae01.alicdn.com/kf/H1e303fdae72d4e4e9e7eafdcc327314ci.png"/></a>

## Basic information

This project is based on ESP8266 modul, a cheap [DHT22](http://s.click.aliexpress.com/e/bfv69KpK) sensor and a [CO2 and VOC sensor](http://s.click.aliexpress.com/e/KJ7eKX6s) that can be found on AliExpress! **The sensor is the same that Elgato EVE Room (gen 1) has for indoor air quality monitoring!**
</br>

<a href="http://s.click.aliexpress.com/e/KJ7eKX6s">
<img border="0" alt="" src="https://github.com/HomeKidd/ESP8266-HomeKit-Air-Quality-Sensor/raw/master/images/IAQ-CORE%20C.jpg" width="350">
</a> </br></br>

**Features:**
* Indoor Air Quality Index
* Indoor CO2
* Indoor VOC density
* Indoor Temperature (only in 3rd party apps...thanks to Apple)
* Indoor Humidity
* Sensor Fault detection

**Sensor properties:**

The sensor based on technology called [MEMS](https://en.wikipedia.org/wiki/Microelectromechanical_systems) metal oxide sensor technology.

* It takes about **5 minutes** for the sensor to heat up. Until that HomeKit will show Air quality is `Unknown`, VOC density and CO2 values will be `0`! First functional reading after start up appears in at least 5 minutes. So **keep in mind that it takes about 5 to 10 minutes for the sensor to work properly!**

* The iAQ-Core sensor module is used to measure VOC levels and provide CO2 equivalent and TVOC equivalent predictions. The data is available via I2C bus. The sensor itself is protected by a plastic cap and a filter membrane,  which should NOT be removed and touched.

* I2C bus `SDA` and `SCL` pins **must be** pulled up via 10K resistors according to iAQ Core C's [datasheet](https://ams.com/documents/20143/36005/iAQ-core_DS000334_1-00.pdf)! More about that in [Hardware Setup](https://github.com/HomeKidd/ESP8266-HomeKit-Air-Quality-Sensor/wiki/Hardware-setup)!

* Other, cheaper sensors are on the market. One of these are _CCS811_ which comes from the same company that makes iAQ Core C. The CCS811 sensor wasn't that reliable, so i've decided to use iAQ Core C. This sensor works for me since 2016 and still reliable!

* The Air Quality Index calculating is implemented from Elgato EVE Room which using the same iAQ Core sensor for indoor air quality monitoring, so i've used this as reference to calculate IAQ index!

**Air Quality Index:**

* _From 450ppm to 700ppm HomeKit shows that air quality is `Excellent` </br>_
* _From 700ppm to 1100ppm `Good` </br>_
* _From 1100ppm to 1600ppm `Fair` </br>_
* _From 1600ppm to 2100ppm `Inferior` </br>_
* _Above 2100ppm air quality is `Poor` </br>_
* _Under 450ppm is `Unknown`_ </br> 


<img src="https://github.com/HomeKidd/ESP8266-HomeKit-Air-Quality-Sensor/raw/master/images/Image_1.png" width="550"/> </br></br>
<img src="https://github.com/HomeKidd/ESP8266-HomeKit-Air-Quality-Sensor/raw/master/images/Image_2.png" width="550"/> </br></br>

<img border="0" alt="" src="https://github.com/HomeKidd/ESP8266-HomeKit-Air-Quality-Sensor/raw/master/images/pcb_front.png" width="350">
<img border="0" alt="" src="https://github.com/HomeKidd/ESP8266-HomeKit-Air-Quality-Sensor/raw/master/images/pcb_back.png" width="350">

------
[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CEYEK69ZYG69S&source=url)<br/>