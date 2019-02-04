The aim of this project is to implement an IoT system which is able to detect the presence of movement in the sidewalk. So the goal of this project is the implementation of a modular and scalable system to control public lights, saving energy but preserving adequate levels of comfort and security. The overall system has some degree of fault tolerance and fail-safe behavior. 

In order to exhibit a realistic behavior, the public lights were replaced by LEDs. All public lights have their own controllers which are interconnected via an I2C bus.


![circuit](https://i.imgur.com/siBXSEL.png)

This image represents the circuit diagram of the system, the blue, and the orange wires are required to reproduce the coordinates of the cells. To represent the X we just need to plugin/off the 4 left orange wires, and to represent the Y value we plugin/off the 4 right orange wires. The left red LED coordinates will be represented by the X and, and the right LED coordinates are represented by (X+1, Y).

The purple wires are related to checking the led failure/open circuit and the yellow LED is turned ON when there's any failure.

To reproduce the movement of someone we are using a potentiometer per cell. It’s important to notice that the A4 and A5 pins of the Arduino board are reserved to the I2C connection which is not represented in this diagram to keep it more simple to understand and visualize.  




