# Frequently Asked Questions

## How much does an Arbalet cost?
In short, say 190€ distributed as is:
* 5m LED strip: 80€
* Arduino board: 20€
* Wood: 25€
* Glass: 15€
* 5V AC adapter: 10€
* Cheap table to hack: 10€
* Other: 30€ (micro-USB, electronics, tape, paint)

In practice it will depend of where your place is (China or US have cheaper LED strips/electronics, no importation taxes...), the prices of your local stores, and the pieces you decide to buy, salvage and reuse, or ignore.

## What sensors does the table have or will have?
Currently none, sensors will come later. The existing apps that require inputs use a USB keyboard or joystick. But you can obviously plug any sensor that has a driver for your OS and a Python API.

Like other LED table projects, we may use infrared lights and reflection as a *touch* interface. The difficulty is that this kind of sensor is not sold as a ready-to-use strip and will require more electronics hacking and plenty of wires/multiplexers that increase a lot the complexity of Arbalet building.

Consider also writing nice interactive apps with a Kinect or a [Leapmotion](https://www.leapmotion.com/) for instance. 

## Can I try the system before buying anything?
Yes, you can use the simulator and see if Arbalet is really what you're looking for. You'll be able to execute the `arbapps` existing application and also develop your own. Just follow the software tutorials without activating the `--hardware` argument.

## Can I use Arbalet in C++, Java, or <put any language here>?
The essence of Arbalet is to be accessible to everyone with a programming language that is easy to learn, interactive and open to the outside world (libraries and data). Python was the initial choice for this reason.
Consequence of this choice are the need of fastest system to talk to the LED strip (Arduino) and globally slower programs than compiled languages. 

If the community is interested in other API's the project may evolve, but as for now, using another language X should be achieved by creating an app coded in X that streams JSON models to the `Arbaserver` via a [ZMQ publisher](http://zeromq.org/) that is basically compatible with ~250% of existing programming languages in this world. A detailed tutorial about creating an Arbalet client in another language will be [[here]] soon.

If your only motivation is to use a faster language for a high refresh rate then the Arbalet software SDK is not made for you. You should program directly the Arduino microcontroller itself or any SoC without Operating System. But interface to the rest of the world (cloud data, joysticks, libraries) will be lower level and less easy.

## How can I contact you?
Send an e-mail with what you find on my [Github profile](https://github.com/ymollard)