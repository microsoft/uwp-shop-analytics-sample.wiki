[IN PROGRESS]
# Hardware Requirements
To create the IoT Device that can detect exit or entry through a door or other enclosed structure, you will need the following hardware:
* IoT board running Windows 10 IoT Core (view support boards and get started [here](https://developer.microsoft.com/en-us/windows/iot/getstarted))
* 2 x Infrared beam break sensor (I used [these](https://www.adafruit.com/products/2168) sensors from adafruit)
 * Note - the sensors I used have a range of up to 20 inches. I your enclosure is bigger than 20 inches, you may need a more powerful LED/sensor
* 2 x pull-up resistors for the IR beam break sensors
 * The requirements will vary depending on the board you use. For Raspberry Pi 2, I used 10K resistors
* Optional: 2 LED used as sensor indicators (to notify you of the state of the beam break sensor)
* Optional: 2 x pull-up resistors for the LEDs
 * I used the LEDs from this [sample](https://developer.microsoft.com/en-us/windows/iot/win10/GetStarted/rpi2/sdcard/stable/getstartedstep4), and so I needed 2 x 220 ohm resistors
* Some sort of enclosure to fasten the IR beam sensors and make sure they are aligned (such as a door or prototype door)
* Fasteners for the IR beam sensor (glue, tape, nails, etc...)

#Schematic
Below you can find the schematic that matches the code exactly using a Raspberry Pi 2 device. A brief explanation is included.
* IR LEDs are on the left and are always on (when the Raspberry Pi 2 has power)
* IR sensors are on the right
 * Blue wire indicates bridging the digital pins for the IR sensor to the Raspberry Pi 2
 * The IR sensors are connected to 10K pull-up resistors
* LEDs are in the middle (towards the left)
 * Green wire indicates bridging the digital pins from the LEDs to the Raspberry Pi 2
 * The LEDs are connected to 220 OHM pull-up resistors
* Red wire always bridges to hot (5V)
* Black wire always bridges to ground
![Iot Schematic](https://github.com/Microsoft/uwp-shop-analytics-sample/blob/master/Images/IoTSchematic.png)