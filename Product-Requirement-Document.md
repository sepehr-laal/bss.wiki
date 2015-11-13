#Blind Spot Sensor (PRD)
_By: Raghad Boulos; Madeleine Roche; Sepehr laal; Travis Pow_

_Oct. 10 2015_

_Rev. 0.1_



## Revision History:

|  Version  |             Summary	                                       |      Date	 |    By   |
|:---------:|:----------------------------------------------------------------:|:---------------:|:-------:|
|    0.1    |  The start of the document to include all project requirements   |    10/25/2015   | Raghad  |     
|    0.2    |                                                                  |                 |         |
|    0.3    |                                                                  |                 |         |
|    0.4    |                                                                  |                 |         |
|    0.5    |                                                                  |                 |         |			
			
			


### INTRODUCTION
Almost all modern cars come with a handful of sensors within their side mirrors which alert the driver when another object is in their car’s blind spot section. The presence of this sensor has proven to be extremely helpful to driver’s sight and awareness of their surroundings. However, not all drivers own the latest and greatest model of their car, but should still have access to use the technology.

### Product Objective
The main objective is to create a low-budget blind spot sensor which is fully functional and can be used with any car. The final product must visually alert the driver when a moving object is within the car’s blind-spot.

### Purpose
The purpose of this project is to enhance road safety. 



### Requirements and Specifications 

|      Marketing Requirements       |      Engineering Requirements     |      Justification       |
|:---------------------------------:|:---------------------------------:|:------------------------:|
| The product should be self-operable| Must be connected to the car's turn signal controller (simulated with a button switch) | Ensuring it is only activated when the user intends to turn | 
| No maintenance needed | Must be connected to the car's battery (simulated with a 5 or 12 Volt power supply)| Ensure no powering  or any other maintenance needed |
| Climate proof (high/low temps, rain) | The sensor must operate between -40 C to +85 C | Temp. range must satisfy industrial range to ensure the proper operation at extreme weather temperature|
| Detect objects in blind spot within a 5th of a second | Sensor (insert name) will be used | The indicated sensor sends signals every 48 ms |
| Alert the user | Use of an LED | An LED is used to not overly distract the user|
| Product should attach to vehicles side mirrors | Device size is within (insert size TBD) | (insert why we picked the indicated size TBD) |
| Low cost | the product price will be at least ~ $55 | AVR  $2.48;   AVR Programmer  $19.95;   Ultrasonic Range Finder   $29.95 |



### Used Components:
#### AVR 8 Pin 20MHz 8K 4A/D - ATtiny85:
Atmel’s itty-bitty ATtiny85 8-Bit Processor. 8K of program space, 6 I/O lines, and 4-channel 10 bit ADC. Runs up to 20MHz with external crystal. Package can be programmed in circuit.

#### Tiny AVR Programmer:
The ATtiny45 and 85 are a couple of really cool little MCUs but did you know you can program them in Arduino? That’s right, now you can shrink your Arduino projects down to “tiny size” by moving your code straight over to these small but capable ICs. The standard method for programming the ATtiny ICs involves a breadboard, lots of jumper wires and a hardware programmer, but David Mellis over at MIT Media Lab has simplified the process by laying out this handy USB programmer.

The Tiny AVR Programmer plugs directly into your USB port and provides a programming socket for the ATTiny45 and 85. Just slot an ATtiny with a DIP footprint into the socket, plug the programmer into your USB port and start up the Arduino IDE. After installing the proper board definitions, you simply program it the same way you would any other Arduino board. The programmer even breaks out the IC pins to female headers so you can easily prototype around the ATtiny without pulling and plugging it over and over. There are two ISP headers that have also been broken out so you can use the programmer of solder in a 6-pin header for other AVR microcontrollers!

#### Ultrasonic Range Finder - LV-MaxSonar-EZ0:
This is the fantastically easy to use sensor from Maxbotix. We are extremely pleased with the size, quality, and ease of use of this little range finder. The serial interface is a bit odd (it’s RS232 instead of standard TTL), but the PWM and Analog interfaces will allow any micro to listen easily enough. The sensor provides very accurate readings of 0 to 255 inches (0 to 6.45m) in 1 inch increments with little or no dead zone!

#####Features:
* 42kHz Ultrasonic sensor
* Operates from 2.5-5.5V
* Low 2mA supply current
* 20Hz reading rate
* RS232 Serial Output - 9600bps
* Analog Output - 10mV/inch
* PWM Output - 147uS/inch
* Small, light weight module 