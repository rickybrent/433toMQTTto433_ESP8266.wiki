I bought a Flower Angel 18R/ST6 Universal Ceiling Fan Remote Control Kit, which visually looks exactly like several other remote fan control kits on Amazon.

This fan kit doesn't use 433 mhz, but you can still wire it up to the remote control. While it takes a 9-volt battery, it will run off the 5 volts provided by ESP8266 chips (at least, by the Wemos D1 Mini.) The remote is mostly empty space; unscrew the back, take it apart carefully, and attach the ground to the ESP8266's ground and the power to the ESP8266's power. 

There are pins along the bottom right that correspond to the buttons on the remote. There is also an unused button not used by the fan; it lights the led when pressed, but does not seem to do anything.

![Circuit from the Remote Control](http://rickybrent.com/images/fan-remote-circuit.jpg)
From the bottom right toward the top, the pins do this:
Nothing, nothing, nothing, light/dimmer button, fan high, fan medium, nothing, fan stop, fan low.

Solder wires from the remote to the GPIO pins of your choice, alter the code appropriately, and you can start controlling the fan over MQTT. 

The single light button toggles the lights when pressed, dimming and brightening when it is held down. Dimming was too difficult to reliably control over MQTT, but toggling works, though the program can get mixed up on if it is off or on if the ESP8266 reboots with the light turned on. 

There is a configuration example for Home Assistant available here: 
[HomeAssistant-configuration-example](HomeAssistant-configuration-example)