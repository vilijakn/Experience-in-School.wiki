Welcome to the ESP8266-IoT-soldering wiki!

## Introduction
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