
# Geolocation
The geolocation is the identification of the real-world geographic location of an object, such as a radar source, mobile phone or Internet-connected computer terminal. Geolocation may refer to the practice of assessing the location, or to the actual assessed location. Geolocation is closely related to the use of positioning systems but may be distinguished from it by a greater emphasis on determining a meaningful location (e.g. a street address) rather than just a set of geographic coordinates [1](!https://en.wikipedia.org/wiki/Geolocation).

There are few ways to perform geolocation, the most important is the Global Positioning System (**GPS**) is a space-based navigation system that provides location and time information in all weather conditions, anywhere on or near the Earth where there is an unobstructed line of sight to four or more GPS satellites.[1] The system provides critical capabilities to military, civil, and commercial users around the world. The United States government created the system, maintains it, and makes it freely accessible to anyone with a GPS receiver.

# Why is important for B-Pi?
To know in which place of the world you are, we need to obtain the coordinates of geolocation, the are to ways:
* Using the GPS that this included in your cellular one
* Using the GPS that this included in the device, this one will be used in any case that you do not have your telephone near you.

## GY-NEO6MV2
The NEO-6 module series is a family of stand-alone GPS receivers featuring the high performance u-blox 6
positioning engine. These flexible and cost effective receivers offer numerous connectivity options in a miniature 16 x 12.2 x 2.4 mm package. Their compact architecture and power and memory options make NEO-6 modules
ideal for battery operated mobile devices with very strict cost and space constraints. 
![GPS](http://i.ebayimg.com/00/s/NjAwWDYwMA==/z/NGQAAOSwpDdVan4n/$_35.JPG)
### Specifications
* Power Supply Range: 3 V to 5 V
* Model: GY-GPS6MV2
* Ceramic antenna
* EEPROM for saving the configuration data when powered off
* Backup battery
* LED signal indicator
* Antenna Size: 25 x 25 mm
* Module Size: 25 x 35 mm
* Mounting Hole Diameter: 3 mm
* Default Baud Rate: 9600 bps

# SIM800 
SIM800 is one of the most commonly used GSM module among hobbyists and Arduino community. The hield allows an Arduino board to connect to make/receive voice calls and send/receive SMS messages. 

### Specifications
* Chip: SIM800L
* Voltage: 3.7-4.2V
Support networks: Global quad-band network
*Module size: 2.5cmx2.3cm
*TTL serial port for serial port, you can link directly to the microcontroller. No need MAX232
*Power module automatically boot, homing network
Onboard signal lights all the way . It flashes slowly when there is a signal, it flashes quickly when there is  no signal


### Links
* [Data sheet GY-NEO6MV2](https://www.openimpulse.com/blog/wp-content/uploads/wpsc/downloadables/GY-NEO6MV2-GPS-Module-Datasheet.pdf)
* [Tutorial SIM800L](http://www.ayomaonline.com/programming/quickstart-sim800-sim800l-with-arduino/)
* [Tutorial en Ingles SIM800L](http://cetroniconline.blogspot.mx/2015/08/tutorial-arduino-v-modulo-lonet-gsmgprs.html)
* [Otra opción de programación Tkinter](https://docs.python.org/2/library/tkinter.html)