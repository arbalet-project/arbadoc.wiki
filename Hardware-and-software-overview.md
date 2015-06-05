# Hardware and Software overview

Arbalet is a set of several systems communicating together:
* A multicolor LED strip of several meters long
* An [Arduino](http://en.wikipedia.org/wiki/Arduino) board implementing the protocol of the strip
* A laptop running the rest of the software
* A software development kit called _arbasdk_ providing simulation, tools and easy communication with hardware
* Python applications called _arbapps_ being the actual games or light animations

All hardware components are placed inside or above a furniture like a coffee table. Each LED is isolated from the light of others inside little closed squares formed with a plastic or wooden grid. Overhead the grid, a glass with a privacy film ensure the dispersion of the light (and incidentally allow to put objects on the table).

According to your usage, the laptop can be replaced by:
* A [Raspberry Pi](http://fr.wikipedia.org/wiki/Raspberry_Pi) board to make the table autonomous
* A server concentrating client streams, to be mainly used in class (see Education section)

## The LED strip
To simplify conception, Arbalet uses addressable LED strips. Indeed, using conventional LEDs would require a lot of wires, soldering and electronic conception to be able to address individually each light from the computer that can be hard for beginners. Several manufacturers sell addressable color LED strips that make the conception of Arbalet really easier.

The **addressable** characteristics of the LED strip in primordial. It means that each LED can be driven independently from others. Non-addressable LED strips will usually require that all the LEDs are lit with the same color, or at least that several LEDs are lit with the same color. However we need to be able to give each single LED a different color from others. Each LED is given an address that identify it among all others, what explains this _addressable_ keyword.

## Control
Arduino is an opensource programming board embedding Input/Output pins to communicate with external hardware. Arduino's microcontroller is programmable in [Processing langage](http://en.wikipedia.org/wiki/Processing_%28programming_language%29). However to benefit from a simpler high level language, computing power, connection to the real world and from plenty of libraries and software tools, the Arduino board is only used for real-time communication with the LEDs while the user application (game, light effect...) runs on a conventional computer or a Raspberry Pi with the Arbalet SDK.

This choice of controlling the table from a computer instead of a micro-controller is not anodyne. Most of our computers run an Operating System in charge of sharing hardware resources like the CPU time. Although processes are prioritized the OS does it best to be fair and equitable with all running processes but cannot ensure that the Arbalet controller will be executed often enough to reach your desired update rate. A consequence of this is that some of your applications might behave slightly differently (speeder/slower) on different computers.

Another consequence of this is that it is not possible to generate the low-level signal driving the LEDs, that requires a precision of some microseconds, so this role is given to the Arduino that has no OS and is dedicated to this job.

## Arbalet SDK for Linux, Windows and MacOS
The Arbalet Python SDK (_arbasdk_) provides a simple configuration and runtime environment to create applications.
At the time the first version of this wiki is written, the SDK has only been tested on Linux and may need few software improvements to work on Windows, which are in the high-priority TODO list. Theoretically, written in Python it is fully portable and multi-platform. The setup script [soon on pip] installs instantly all packages and dependencies. Only the Windows OS will require a preliminary installation of Python.

## What size is Arbalet in terms of centimeters and LEDs?
The default Arbalet geometry is 15 lines x 10 columns (= 150 pixels) over a 50x50cm table, but you may want to create a bigger table with 300, 450, 600, or even more pixels. Also, your wiring may be different than the default one.
In those cases you will need to write a new config file (no worries, this will be only 20 minutes long). Config files are stored in the arbasdk/config/ folder, they describe the physical characteristics of your table. Whatever your size is, all Arbalet apps will scale to your table. [Documentation to come]

## My hardware is now configured, how to create a new Arbalet app?
The arbasdk provides all you need to send colors to your table, the ipython notebook folder (arbasdk/notebooks/) is a good start to get familiar with the Arbalet API.
The next step will be to have a look to the _Arbapp_ interface, from which you should inherit to implement most of your applications. You'll get everything in less than 1 hour and start writing your app quickly.

### Sound, joysticks and sensors
Light effects are even better when associated to sounds and music, although there is no default way to play sound with Arbalet, using a Raspberry pi will allow you to plug speakers and integrate them to your table. USB joysticks, keyboards and sensors may also be plugged to the Pi, and advanced users can use its GPIO to plug non-USB devices to Arbalet. There is no Arbalet-specific hardware or software interface to control sound joysticks and sensors, you can use the _pygame_ module to access the first two, or more generally the python lib provided by the manufacturer of your device.

Need some ideas? You could plug touch screens, TFT screens, leapmotion, ...

Right now, Arbalet still has no official input device, they will come...