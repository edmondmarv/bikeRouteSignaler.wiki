## Brainstorming: How We Got Here

Through the course of this project we were interested in exploring/creating devices that could better keep cyclists safe while riding on the street. As cyclists we felt like turning was one of the most dangerous aspects of riding on streets with cars so we wanted to address this problem. 

One idea we came up with was a signaling system that could be remotely controlled from the handle bars and display the signal on the cyclists back. We came up with a few possible versions of both the remote and the back display.  

Potential handlebar remote capabilities:

- Only left and right buttons
- Left and right buttons with a GPS navigator screen showing your route
- Left and right buttons with GPS navigator screen showing route and possibility for back signal to sync with GPS to signal automatically based on the cyclists route without the need for the cyclists to press the turn signal buttons

Click [here](https://github.com/edmondmarv/bikeRouteSignaler/wiki/Project-Plan) for sketches of the handlebar remote.

Potential back display options:

- Cardboard cutouts of an arrow mounted on the servo moving left/right
- Cardboard cutouts of arms/hand mounted on the servo moving left/right
- Large flexible lightweight LED screen mounted on vest displaying direction signals (arrows, pointers, fade in/flash the specified turning direction like a car light)
- Large flexible lightweight LED screen mounted on vest displaying direction signals (arrows, pointers, fade in/flash the specified turning direction like a car light) with added capability of displaying any message set by the user (e.g. I love NYC)

Click [here](https://github.com/edmondmarv/bikeRouteSignaler/wiki/Project-Plan) for sketches of the back display.

In terms of communicating between the two devices, the idea is for the handlebar remote to send messages using MQTT and for the back display to read from MQTT and implement the action.


## Technical Implementation

For this lab we used two raspberry pis, one touch sensor, one servo, one motor and one batter pack. Both Pi’s were plugged into outlets. 

In the cardboard box mounted on the handlebars, the first Pi was connected to the touch sensor (8 and 12). When touched, the copper touchpads on the outside of the cardboard dox send a signal to MQTT. 

The second Pi in the pouch in the back of the vest reads the message from MQTT and causes the servo / motor to rotate. 


Click [here](https://github.com/edmondmarv/bikeRouteSignaler/wiki/Code-Architecture) for code scripts.

## Changes From the First Iteration

- In the first iteration we used a fabric vest. For the final we got the actual reflective vest which made the device much more realistic. However, even using the fabric vest made us think about how we would need to attach and hide different pieces of the device on the vest. 
- While we were prototyping we were debating between using red and green buttons as opposed to the touch sensors. We decided to use the touch sensor because: 
1. It requires a lighter touch which we think is a benefit so the person can keep both hands on the handlebars more easily
2. We could make the size of the touchpad much larger than the size of the button which for the same reason, ease of use, we thought was important
3. We did not want to associate red and green with left and right, we thought that would be confusing for the user
4. The touch sensor fit better in the box.

- In the first iteration the ‘arm’ stayed in the direction the user pressed until another direction was selected. In this first version we considered adding a ‘straight ahead’ button. In the second version we added a command telling the ‘arm’ to return to center after five seconds. This way even if the rider forgot to press the ‘straight button’ it would return to straight after the turn so as not to confuse drivers or riders behind them.
- In the first iteration we used a popsicle stick for the ‘arm’ but found this was too flimsy and hard to see. For the next iteration we wrapped the popsicle stick in neon tape which made it stronger and stand out. 

### Media

![](https://github.com/edmondmarv/bikeRouteSignaler/blob/main/inside_box.jpg)
![](https://github.com/edmondmarv/bikeRouteSignaler/blob/main/inside_small_gps.jpg)
![](https://github.com/edmondmarv/bikeRouteSignaler/blob/main/inside_pouch.jpg)
![](https://github.com/edmondmarv/bikeRouteSignaler/blob/main/back.jpg)

![](https://github.com/edmondmarv/bikeRouteSignaler/blob/main/Video_device_testing.mov)

## More User Testing and Feedback

Over the last two weeks we tested the device with a handful of peopleand received insightful feedback. This feedback came both from the project open house on 12/7 and from demos with other users. Feedback included:
This is a really good idea for bike safety
This is something I would buy
This is great for last minute turns when you don’t have time to put your arm out
It can be hard to tell what arm signals really mean so this device helps make it clear
It would be especially great if there was a fail safe so that if I lean to the left or right the ‘arm’ automatically points in the direction I am turning 

In addition to explicit feedback, watching the other people interact with the device was also informative. Two of the biggest challenges we saw consistently were:
Users didn’t know about the five second delay so they would push the button a lot of times. ALthough this could be fixed with a 
Because the user can’t see their own back it is hard for them to know for sure the ‘arm’ worked. In the future some way of confirming this on the handlebar device could help. 

### Media

![](https://github.com/edmondmarv/bikeRouteSignaler/blob/main/large_gps.jpg)
![](https://github.com/edmondmarv/bikeRouteSignaler/blob/main/open_house_1.jpg)
![](https://github.com/edmondmarv/bikeRouteSignaler/blob/main/open_house_2.jpg)

## Final product

### Media

![](https://github.com/edmondmarv/bikeRouteSignaler/blob/main/small_box_2.jpg)

