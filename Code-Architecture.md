## Technical Implementation

For this lab we used two raspberry pis, one touch sensor, one servo, one motor and one battery pack. Both Pi’s were plugged into outlets. 

In the cardboard box mounted on the handlebars, the first Pi was connected to the touch sensor (8 and 12). When touched, the copper touch pads on the outside of the cardboard box send a signal to MQTT. 

The second Pi in the pouch in the back of the vest reads the message from MQTT and causes the servo / motor to rotate. 

***

### Turn Signal Sender 
When a user presses either "Left" or "Right", this sends a signal to MQTT which is received by my partner's Raspberry Pi.

[Turn Signal Sender](https://github.com/edmondmarv/bikeRouteSignaler/blob/main/touch_sensor.py)

### Turn Signal Reader
When a directional signal is sent to MQTT, this python script reads the message from MQTT causing a reaction within the Servo Motor to rotate the signal arm.

[Turn Signal Reader](https://github.com/edmondmarv/bikeRouteSignaler/blob/main/touch_reader.py)
