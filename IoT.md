## Introduction
This project is for finding a way how to make a prototype system that incorporates a GPS tracking module with a website and a database.

## The process
First the Pycom Pytrack with LoPy4 module with antenna was connected to LoRaWAN network through The Things Network to receive the coordinates of the module.
Using Node.js console Node-RED was running on localhost, a database has been created with node using SQL language on Node-RED. Also, there had to be inital manually with SQL inserted coordinates, so there is something to update.
The coordinates were extracted as a string from The Things Network and Inserted into a database also via node with SQL commands. JavaScript function has been inserted along with SQL insertion, for updating the coordinates to database.

![](https://github.com/vilijakn/ESP8266-IoT-soldering/blob/master/codejs.PNG?raw=true)

This is the finished nodes with codes look:
![](https://github.com/vilijakn/ESP8266-IoT-soldering/blob/master/node%20red.PNG?raw=true)

Using Python Flask a website has been created and data extracted from database and inserted into a map. Here are the project codes:
[Project codes](https://github.com/vilijakn/ESP8266-IoT-soldering/tree/master/python%20flask%20html)

[Video for visualization](https://youtu.be/dHH4ugcbPUM)

The Pycom module has been running a project with to main programs, where one was for communicating with LoraWAN network (code from Pycom.io), and another for running the website with coordinates in map.
![](https://github.com/vilijakn/ESP8266-IoT-soldering/blob/master/map.PNG?raw=true)
