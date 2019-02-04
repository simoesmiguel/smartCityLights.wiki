# **Movement Prediction**

So, to detect correlated movements, when the Arduino receives a message with the event 1, it saves the source and the timestamp of that message. 
Then, when movement is detected we have a bunch of functions that will actuate in order to predict some correlated movement.

First things first, the first function that is called is the _**predictMovement()**_ function and the first thing that it does is to check if the array with the last received timestamps and sources is empty. If it’s not, the function _**predictFutureCoords()**_ is called and, as its name suggests, it predicts the future coordinates of the movement (we can see it in the next figure).

![](https://i.imgur.com/IF7tsqI.png)

The cellId variable is just the id of the cell in which was detected movement. 

Soon after, the function _**isDiagonal()**_ is called and it returns true if the predicted movement is in the diagonal direction and false otherwise (this function is depicted in the next figure).

![](https://i.imgur.com/N3OhjS2.png)


Then, some calculations are computed in order to check if the speed of the movement is lower or greater than 5.6 m/s. If so, a message with the event 2 is sent to the predicted coordinates, and when a message of this type is received, the correspondent Arduino cell, which is described in last 8 bytes of the message, will change its state to the maximum value (LED full ON). 
So, in the next image, it’s possible to figure out the behavior of the function _**predictMovement()**_.

 
![](https://i.imgur.com/Gc0e8d5.png)


Like it’s possible to see in the image before any message been sent to any neighbor, the function checks if the predicted could belong to its partner from the same Arduino. If this situation happens, no messages will be sent, the Arduino will just adjust the led brightness of the predicted cell. 
If any movement was predicted, the function returns true, otherwise, it returns false.

Now, addressing other important and intelligent function of our system, the _**neighbors()**_ function is responsible for calculating the address and the coordinates of all neighbor cells given any two coords X and Y. And this is an extremely relevant work because without it most of our system would not work. Any time that a message is sent, this function is called and only after it, the message’s body is filled with all the parameters.

To make this function more general it allows passing an extra argument which is the **howMany** argument that expresses the number of neighbors that we want to calculate. This is useful because depending on the context of the message, the number of neighbors will be different (for instance, for the clock synchronization process we just want to send the clock to four neighbors).
In the next image, we can see this function.


![](https://i.imgur.com/eqvWt9c.png)


# Clock Synchronization

This is a crucial and slightly sensitive part of the system because without it the movement prediction won’t work due to the difference of clock times between different Arduinos. Without clock synchronization, the computation of the timestamp differences between movements would be useless, and therefore the speed values will be anything but trash. So to make possible the prediction of correlated movements is important to have the same clock in all Arduinos and to reach this objective we did some functions that help us in this process.

In the setup function, the function _**clockSync()**_ is called in order to send the Arduino's clock to its 4 neighbors while the first 5 seconds don’t pass.

![](https://i.imgur.com/AAwd9Ut.png)


At the same time, the Arduino is receiving similar messages from its neighbors and it saves the difference between its clock and the neighbor's clock in an array. 

![](https://i.imgur.com/LzE1naI.png)

After the first 5 seconds for clock synchronization, the Arduino calculates the average of all the elements of the array _**timestampsDifferences**_ and saves this value in a global variable so it could access to it in any part of the code. For instance, when a message is sent,  in the timestamp field, instead of putting the **millis()** value, we put the **millis() - avg_difference** value. 

![](https://i.imgur.com/X0olC3a.png)


