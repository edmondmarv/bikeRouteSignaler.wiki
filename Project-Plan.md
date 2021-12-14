## Section 1. Big Idea

Create a suite of devices that can help keep cyclists safe while riding on the street. We envision this to include the following:
A reflective vest the user can wear over their clothes with the following added capabilities:
A large paper LED display on the back that is lightweight and can signal the users movements like stop/left/right
Hands/arrows made of cardboard or plastic that will rotate out to the left or right to signal the user is turning (like a person using their hand to signal turning without the system)
A GPS/navigator/control device on the bike’s handlebars that the user can use to see their route and either press a button to turn on the turn signal or the GPS can directly turn on the turn signals if the user is following a route
The two devices will send messages using MQTT 


Reflective vest:

![](https://github.com/edmondmarv/bikeRouteSignaler/blob/main/image1.png)

Reflective vest add on ideas:

![](https://github.com/edmondmarv/bikeRouteSignaler/blob/main/image4.jpg)

Examples of bike GPS displays(~2.5’’ x 1.5’’):

![](https://github.com/edmondmarv/bikeRouteSignaler/blob/main/image3.png)
![](https://github.com/edmondmarv/bikeRouteSignaler/blob/main/image5.png)

Device sketches:

![](https://github.com/edmondmarv/bikeRouteSignaler/blob/main/image2.jpg)

## Section 2. Timeline

* 11/22: order parts
* 11/23 - 11/28: experiment with servo and creating arrows/hands that rotate out to each side to signal turning, set up button messaging for turn signals
* 11/29 - 12/2: as parts arrive build, out GPS/navigation system for GPS display and signaling for vest display

## Section 3. Parts Needed

* Vest
* Paper display 
* GPS display
* Cardboard
* GPS sensor 
* Servo
* Battery pack 
* Touch sensor 

## Section 4. Risks/Contingencies

* Not getting the parts in time
* Parts not working in the way we are planning to use them
* Code for GPS navigation system may be harder to implement than we are expecting

## Section 5. Fall-back Plan

A simpler version of the proposed idea (e.g. just the signaling device using the manual buttons or just the GPS/navigation system)


## Data Requirements

* Retrieve lat/long coordinates from Google Directions API
* Pass coordinates to Folium function for route details
