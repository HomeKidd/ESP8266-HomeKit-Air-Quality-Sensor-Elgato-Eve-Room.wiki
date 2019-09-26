# Welcome to the ESP8266  HomeKit Air Quality Sensor wiki!

[![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CEYEK69ZYG69S&source=url)<br/>

[![Instagram URL](https://img.shields.io/twitter/url/https/www.instagram.com/homekidd?label=Follow&logo=instagram&style=social)](https://www.instagram.com/homekidd) [![FaceBook URL](https://img.shields.io/twitter/url/https/www.facebook.com/HomeKiid?label=Like&logo=facebook&style=social)](https://www.facebook.com/HomeKiid) [![YouTube URL](https://img.shields.io/twitter/url/https/www.youtube.com/channel/UCkqC_6j1uyYVv7SO3jPe7KA?label=Follow&logo=youtube&style=social)](https://www.youtube.com/channel/UCkqC_6j1uyYVv7SO3jPe7KA)

------

# WORK IN PROGRESS

## Basic information

This project is based on ESP8266 modul, a cheap [DHT22](http://s.click.aliexpress.com/e/bfv69KpK) sensor and a [CO2 and VOC sensor](http://s.click.aliexpress.com/e/KJ7eKX6s) that can be found on AliExpress! **The sensor is the same that Elgato EVE Room has for indoor air quality monitoring!**
The Sensor that compatible with this project:</br>

**Features:**
* Indoor CO2
* Indoor VOC density
* ~~Indoor Temperature~~ (beta!)
* ~~Indoor Humidity~~ (beta!)

**Sensor properties:**

The sensor using technology called [MEMS](https://en.wikipedia.org/wiki/Microelectromechanical_systems).

* It takes about 5 minutes for the sensor to heat up. Until that HomeKit will show Air quality is `Unknown`, VOC density and CO2 values will be `0`! After heating up, values starts reading from minimum  - `CO2 450ppm and VOC 125mg/m3` - , the sensor needs a little more time. So _it takes about 10 minutes for the sensor to work properly!_

* Other, cheaper sensors are on the market. One of these are comes from the same company that makes iAQ Core C. The company's other sensor wasn't that reliable, so i've decided to use this one. This sensor works for me since 2016 and still reliable!

<a href="http://s.click.aliexpress.com/e/KJ7eKX6s">
<img border="0" alt="" src="https://github.com/HomeKidd/ESP8266-HomeKit-Air-Quality-Sensor/raw/master/images/IAQ-CORE%20C.jpg" width="350">
</a> </br></br>

<img src="https://github.com/HomeKidd/ESP8266-HomeKit-Air-Quality-Sensor/raw/master/images/Image_1.png" width="550"/> </br></br>
<img src="https://github.com/HomeKidd/ESP8266-HomeKit-Air-Quality-Sensor/raw/master/images/Image_2.png" width="550"/> </br></br>

------
[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CEYEK69ZYG69S&source=url)<br/>