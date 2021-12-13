## Python Script for Signal Controller. 
### When a user presses either "Left" or "Right", this sends a signal to MQTT which is received by my partner's Raspberry Pi.


[Touch Sensor](https://github.com/edmondmarv/bikeRouteSignaler/blob/main/touch_sensor.py)


`
import time
import board
import busio
import adafruit_mpr121
import paho.mqtt.client as mqtt
import uuid
client = mqtt.Client(str(uuid.uuid1()))
client.tls_set()
client.username_pw_set('idd', 'device@theFarm')
client.connect(
    'farlab.infosci.cornell.edu',
    port=8883)
topic = 'IDD/rsl252/servo'
i2c = busio.I2C(board.SCL, board.SDA)
mpr121 = adafruit_mpr121.MPR121(i2c)
while True:
  for i in range(12):
    if mpr121[i].value:
      val = f"{i}"
      print(val)
      if val == "8":
          msg = "Left"
          print(msg)
          client.publish(topic, msg)
          time.sleep(5)
          msg = "Straight"
          client.publish(topic, msg)
      elif val == "9":
          msg = "Straight"
          print(msg)
          client.publish(topic, msg)
      elif val == "11":
          msg = "Right"
          print(msg)
          client.publish(topic, msg)
      client.publish(topic, msg)
  time.sleep(0.25)
`