Brief description, encountered problems and working solutions only.

## Sensors:
* Water flow sensor [YF-201S](https://github.com/igrowing/RaspberryPi/blob/master/sensors/yf-201s.py).
 - This is hall-effect sensor. About 450 pulses per liter. There are 1/2" and 3/4" thread versions.
* [Wind speed sensor](https://github.com/igrowing/RaspberryPi/blob/master/sensors/anemometer.py) ([anemometer](http://www.maplin.co.uk/p/maplin-replacement-anemometer-for-n96gy-n09qr#)).
* Button.
* Distant IR temperature sensor [MLX90614](https://github.com/igrowing/RaspberryPi/blob/master/sensors/mlx90614.py) (and similar MLX90615, MLX90614).
 - This is pretty tricky distant temperature sensor. The tricks are:
   1. The sensor has very special I2C treatment of stopbits. [Solution.](https://www.raspberrypi.org/forums/viewtopic.php?p=1103590#p1103590)
    1. The Object 2 temperature is impossible to get. At least, I can't get it :) Please, share your knowledge.
* Barometric pressure, temperature, relative humidity sensor [BME280].(https://github.com/igrowing/RaspberryPi/blob/master/sensors/bme280.py)
* Luminosity/light sensor [MAX44009](https://github.com/igrowing/RaspberryPi/blob/master/sensors/max44009.py).
 - This is not that popular light sensor. It has no additional functions except luminosity measure. It measures the light up to 180K Lux: widest range I found for that sensor size.
* Light, color, proximity and gesture sensor APDS-9960.
 - Buttons are not cool, old fashioned. Let's control the device touchlessly! :)
* [AC current sensing with ADS1115](https://github.com/igrowing/RaspberryPi/blob/master/sensors/read4channels.py).

## Actuators:
* OLED screen 0.96" over I2c (IIC) interface SSD1306
* Relays and AC water valves
* Latching relays and DC water valves with L9110
* Latching relays and DC water valves over I2C with DRV8830
