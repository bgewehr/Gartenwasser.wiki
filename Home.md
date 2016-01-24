Welcome to the Gartenwasser wiki!

This project aims to build a smart sprinkler controller.

Four magnetic valves with attached hall-sensor-flow meters are connected to a 4 channel Relais card controlled by a raspberry pi A+. A LCD keypad module shows the current status and lets the user switch the valves manually on key press. See the [[complete parts list|Parts list]].

Over WLAN the unit is controllable via the mosquitto MQTT broker that's running on the device itself.

For most of the current home automation solutions, mqtt plugins are available so every of these solutions should be able to integrate the device.

To get things running, the two init-scripts in /init.d have to be placed to /etc/init.d and chmod 755 and sudo insserv'ed.

There is an [issue](https://github.com/bgewehr/Gartenwasser/issues/2) with the init scripts that currently lets them not start correctly on boot. I'm working on that.

![](https://cloud.githubusercontent.com/assets/4056277/12535779/b336cb76-c28e-11e5-8717-56a64372fcd5.jpg)

The hoses were simply connected by standard hose connectors:
![hose connectors](https://cloud.githubusercontent.com/assets/4056277/12536272/be3b846e-c2a0-11e5-84e5-a8fe6ec0b23a.jpg)

I can control the unit with several devices, including my smartphone using SmartVISU:
![SmartVISU](https://cloud.githubusercontent.com/assets/4056277/12535946/504e398e-c295-11e5-9f3d-e501b13abedd.png)