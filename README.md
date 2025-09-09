# Arduino-based-PIR-with-DHT11-Sensors
Arduino project for motion and temperature monitoring.
# Introduction

This project helps to detect the temperature and humidity of room as soon as it
detects the human body.
Arduino
The Arduino is a microprocessor. A Microprocessor is a compact programmable
computing device with memory, processing, input, and output pins.

DHT11 Sensor
DHT11 Temperature & Humidity Sensor features a temperature & humidity
sensor complex with a calibrated digital signal output.

PIR Motion Sensor (Passive InfraRed Sensors)
PIR sensors allow you to sense motion, almost always used to detect whether
a human has moved in or out of the sensors range. They are small,
inexpensive, low-power, easy to use and don't wear out. For that reason, they
are commonly found in appliances and gadgets used in homes or businesses.

# The main objective of this project:

 Is to detect room temperature with the help of DHT11 sensor.

 PIR sensor help to detect human body movement.

 When PIR detects any movement DHT11 show the temperature of the room.

# Tools/Environment Used:

 Hardware:

• Arduino UNO board

• USB Connector

• Jumper Wires

• DHT11 sensor

• PIR sensor

 Software:

• Device driver: CH341SER

• DHT header file. // #include<dht.h>

• Arduino – IDE

# Limitations

 It only shows the temperature when any body movement happens.

 Sometimes wrong temperature may be show on the output screen.

 The project does not have a proper interface.

 Since the project is using PIR sensor it does not operate greater than 35 degree Celsius.

 It works properly in LOS (line of sight) only.

# Future Application of the project



 This project should provide proper interface to the user.

 This project in the future can be used as PIR, distance sensor, temperature, RF, etc. but my priority is to control my central heating and exterior lights.

 By making some modification in future DHT11 sensor can also be used to detect temperature and humidity of human body.
