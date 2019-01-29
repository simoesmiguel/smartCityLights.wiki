The aim of this project is to implement an IoT system which is able to detect the presence of movement in the sidewalk. So the goal of this project is the implementation of a modular and scalable system to control public lights, saving energy but preserving adequate levels of comfort and security. The overall system has some degree of fault tolerance and fail-safe behavior. 

In order to exhibit a realistic behavior, the public lights were replaced by LEDs. All public lights have their own controllers which are interconnected via an I2C bus.


![](https://imgur.com/a/4jqcnqJ)


This image represents the circuit diagram of the system, the blue, and the orange wires are required to reproduce the coordinates of the cells. To represent the X we just need to plugin/off the 4 left orange wires, and to represent the Y value we plugin/off the 4 right orange wires. The left red LED coordinates will be represented by the X and, and the right LED coordinates are represented by (X+1, Y).

The purple wires are related to checking the led failure/open circuit and the yellow LED is turned ON when there's any failure.

To reproduce the movement of someone we are using a potentiometer per cell. It’s important to notice that the A4 and A5 pins of the Arduino board are reserved to the I2C connection which is not represented in this diagram to keep it more simple to understand and visualize.  

**# Overall architecture of the software in the controller and lamps**

Our implementation of the system can be divided into three main blocks :  
* Event  processing
* Data Gathering
* Event Communication

In the Event processing block, we handle, mainly, the information sent by the neighbors of both cells of the Arduino. Whenever a message arrives, is processed to get the information about who sent (source), the type of event that was transmitted, when it was sent and the destination of such message.  

Based on the parsed information, it’s possible to define the type of action that must be taken. The action to be taken can vary from just register the timestamp of the nearest neighbors to the detection/prediction of movement.
In data gathering block, we collect data from the environment through the sensors (potentiometers + photoresistor). Each sensor has its own handler. By using the function **_readPotentiometer(...)_** is possible to detect movements inside cells, **_readPhotoresistor()_** allows to determine if it's night or day and according to this information, for instance, we can change the behavior of the actuators.

The last section, Event Communication, handles the communication between different Arduinos, so it's responsible to create and format the message which therefore will be sent to the neighbors. In case the of events like movement detection, the messages are sent to all the neighbors of the cell that detects the occurrence, for that we use **_sendMessage(...)_** function.

By another side, in other cases such as led failure, the message is sent directly to the monitor (cell 0,0 ). The function responsible to handle the last case is **_sendOneMessage(...)_**.
The movement prediction includes the coordination of these three blocks. Based on the information collected through the sensor is possible, to infer the next movement that will be performed and based on this prediction we can perform some action in the actuators.
As mentioned before, through the sensor the can have the information of the state of the system, so to detect the state of the lamps(leds)  we implemented a function, **_checkLedsFailure(...)_**, that in a given delta time checks, for each lamp, if there’s any failure. If so, one message with the event 254 is sent directly to the monitor (to prevent the network overflow, just one message is sent). The monitor, in turn, increments the counter of 254 messages and then the yellow lamp is turned ON. While the number of 254 messages is different from the number of 255 messages, the yellow lamp remains ON. Once the cell (0,0) - the monitor is responsible for changing the yellow lamp state, only this cell is able to increment both counters.





