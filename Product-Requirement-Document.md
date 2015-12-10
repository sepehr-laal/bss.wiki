#Blind Spot Sensor (PRD)
_By: Raghad Boulos; Madeleine Roche; Sepehr laal; Travis Pow_

_Oct. 24 2015_

_Rev. 0.2_



## Revision History:

|  Version  |             Summary	                                       |      Date	 |    By   |
|:---------:|:----------------------------------------------------------------:|:---------------:|:-------:|
|    0.1    |  The start of the document to include all project requirements   |    10/25/2015   | Raghad  |     
|    0.2    |  Fixed missing information about dimension and range data        |    11/24/2015   | Sepehr  |			
|    0.3    |  Modified document to include PCB information		       |    11/24/2015   | Travis  |	
|    0.4    |  Modified document for updated product cost and object detection size| 11/30/2015  | Madeleine |			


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
| No maintenance needed | Must be connected to the car's battery (simulated 9 Volt power supply)| Ensure no powering  or any other maintenance needed |
| Climate proof (high/low temps, rain) | The sensor must operate between -40 C to +85 C and water proof | Temp. range must satisfy industrial range to ensure the proper operation at extreme weather temperature|
| Detect objects in blind spot within a 5th of a second | Sensor MaxBotics will be used | The indicated sensor sends signals every 48 ms |
| Alert the user | Use of an LED | An LED is used to not overly distract the user|
| Product should be attached to the side view mirror | the device must be small enough to fit inside of the mirror's housing | 1) Providing the product extra protection from rain 2) placing it inside of the mirror will ease the connection process  to the battery and the signal controller of the car |
| Low cost does not exceed $200 | The product price will be at most $150 | AVR  $2.48;   AVR Programmer  $19.95;   Ultrasonic Range Finder  ~$85 |
| product must be capable of detecting objects in the car's blind spot | The sensor will detect objects from 0 to 7 feet away from the side mirror, this is the blind spot range | Detects objects at least 4 feet tall and 62 kG, ensuring car, bike, person, etc. are detectable sizes |
Approximate size | w1" x h1.5" x d1" (board only) | Based on the measurements off of various data sheets |
| minimal PCB size does not exceed 3" x 3" | 2 layered PCB that utilizes surface components on both sides to minimize board area and keep it within a board size of 1"x2" | Board contains minimum amount of components that should be able to fit on a PCB within the dimensions of 1"x2"|