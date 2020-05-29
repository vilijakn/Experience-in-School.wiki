# Project 4, semester 3

For this project my part was to develop a simple Managament Application for webshop owner to manage the inventory, database. I did this by using Tkinter, Python and SQL.

Here is the video of it:
[Management Application](https://www.youtube.com/watch?v=s6L5RQQ47rs&fbclid=IwAR1YFD4jypOlqq-BLK2aSgpk86rjWi66iuy-1jUBFulTGKAKL19iptxOlj0)

and the code:
[Python code](https://github.com/vilijakn/Experience-in-School/blob/master/GUI%20v3%20with%20address.py)

# Introduction Project 1
2nd semester's little project to make a design of an amplifier that amplifies the output of a LM35 (-25C to 125C) and inputs to the microcontroller ESP8266, the design is soldered on a vero board. Also, the temperature is shown on website with minimum requirements. The code sent to ESP8266 is written in C programming language with commands of HTML.

## Schematics
First thing to do - is to make the schematics with all the components. Formulas, math, logic is very important here, otherwise things burn down (It did at the end anyways, because who knew that the operational amplifier was put the wrong way).
![](https://github.com/vilijakn/ESP8266-IoT-soldering/blob/master/schematics.PNG?raw=true)

## Setup
A prototype has been made looking to the schematics.
![](https://github.com/vilijakn/ESP8266-IoT-soldering/blob/master/prototype%20making.jpg?raw=true)

## Making the real design
Of course, firstly I measured the prototype, since it worked, I continued to solder components on the veroboard.
![](https://github.com/vilijakn/ESP8266-IoT-soldering/blob/master/final%20product.jpg?raw=true)
Then I had to test the design, and if the voltage on the laboratory compact power supply changes according to the temperature that LM35 senses, then everything was put correctly.
Now moving on to the code for showing the temperature on the website.
The code is this: [code for ESP8266](https://github.com/vilijakn/ESP8266-IoT-soldering/blob/master/temperature%20measurement%20showed%20on%20web.ino)

An example of how it looked on website and the output on console:
![](https://github.com/vilijakn/ESP8266-IoT-soldering/blob/master/Capture.PNG?raw=true)

It was a fun little project, I learned how amplification helps to measure more values of the temperature by increasing the resolution, improved my soldering skills and got an understanding of both how to use and why to use inverting amplifiers, non-inverting amplifiers and buffers.

# Introduction Project 2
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

# Some Coding

## Servo, PHP, HTML, RaspberryPi
Experience with PHP is only when differently controling servo motor, codes are very similar.

The code for HTML website with PHP for turning the servo motor, running on RaspberryPi computer:
[servo PHP](https://github.com/vilijakn/ESP8266-IoT-soldering/blob/master/servo%20angles%20web%20interface)

[Video for Visualization](https://www.youtube.com/watch?v=LB2lcyJcoTg&feature=youtu.be)

## Arduino, C with some LED's and buttons
[Vending machine prototype](https://github.com/vilijakn/ESP8266-IoT-soldering/blob/master/vending_machine.ino)

[State machine](https://github.com/vilijakn/ESP8266-IoT-soldering/blob/master/state_machine.ino)

[LED of bicycle](https://github.com/vilijakn/ESP8266-IoT-soldering/blob/master/LED_bicycle_light.ino)

## Python, SQL

[SQL python GUI](https://github.com/vilijakn/ESP8266-IoT-soldering/blob/master/SQLGUI.py)

[Guess the capital quiz](https://github.com/vilijakn/ESP8266-IoT-soldering/blob/master/quiz.py)
