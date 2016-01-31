# Hardware and Software preliminaries
These step will ensure that hardware and software communicate properly before running more complicated programs. After checking the hardware, uploading the firmware and, if applicable, writing a new configuration file, you will be able to follow the Software tutorials. Let's start by some verifications...

## Preliminary test of the strip
You should follow this test once you have built the hardware to detect any default in your assembly before going further and it becomes less easy to fix the hardware problems.

### Install Arduino drivers and the Arduino IDE
[Install the Arduino software (drivers and IDE)](https://www.arduino.cc/en/Main/Software).
Open the Arduino IDE that you have installed. This IDE allows you to code programs in Processing language, and to upload them onto the microcontroller.

If you are not familiar with Arduino you might want to follow some Arduino tutorials first. At least, check in Tools > Board that the right model of board is selected (Uno or Leonardo) and that the list Tools > Serial port is not empty, meaning that a plugged Arduino is detected.

### Install and test the Led strip library
1) Clone the [Pololu's Arduino library for controlling WS281X chips](https://github.com/pololu/pololu-led-strip-arduino)

2) Move the content of the repository into your `libraries` folder (`/usr/share/arduino/libraries/` under Linux) and restart the Arduino IDE. You should see new examples (LedStripGradient, LedStripRainbow, LedStripColorTester) appearing in the `File > Examples > arduino` menu. Click on one of these to show the code.

3) Change the value of the `LED_COUNT 60` macro to 150 or to the number of LEDs you have. If you have not plugged the Data line of the LED strip on pin 12, also change `PololuLedStrip<12> ledStrip;` to the right pin number.

4) Press Ctrl+U to compile and upload the program. If upload is not successful, use the error messages as clues to fix the issue. Please report them to  improve the documentation: [[Help, community and support]].

5) Plug the AC adapter to your homemade electronic board.
You should see the program being executed. If nothing happens, see [[Troubleshooting#Hardware]], otherwise upload the Arbalet firmware.

## Firmware uploading

1) Using the Arduino IDE again, open the file [arbasdk/hardware/arduino/arbalink/arbalink.ino](https://github.com/arbalet-project/arbasdk/blob/master/hardware/arduino/arbalink/arbalink.ino)

2) If you have a different geometry than 15x10 (=150 pixels), update the macros `WIDTH 10` and `HEIGHT 15`

3) If you have changed the default pin to plug the LED strip (default = 12), update `PololuLedStrip<12> ledStrip;`

4) Press Ctrl+U to compile and upload the program

5) If uploading is successful, your firmware is ready, you might need to create your configuration file below

## Write a new configuration file (if applicable)
There is only a default configuration file for the Arbalet Lack variant. You will need a new one only if you have built your table slightly differently or are in one of these case:
* You have a greater or lower number of pixels than the default table (default = 150)
* You have a different geometry (default = 15x10)
* You have not wired the LED strips by alternating their direction each row
* You have several serial devices connected to your computer

If you are not in any of these cases, then the default configuration suits your hardware, you can skip this step and finish building your table thanks to the assembly guidelines, or, if you are too impatient to run other programs, follow the [[Software tutorials]].

Otherwise, the [arbasdk/config](https://github.com/arbalet-project/arbasdk/blob/master/config/) directory contains all available configuration files.

A configuration file is a JSON file that describes:
* The shape and the number of pixels of your table (must match the number of LEDs in the Arduino sketch if you change it)
* How they are wired (the mapping matrix)
* The communication speed in bauds on the serial bus (must match the speed in the Arduino sketch if you change it)
* The refresh rate; i.e. at what speed the frames must be sent to the device
* The name of the device from the point of view of your operating system

### Mapping matrix
The mapping matrix is certainly the most important field of this configuration file. It specifies, for each pixels in 2D what is its address in 1D. Recall that the table is just a unique LED strip ordered in coil. Based on that, the first LED on the strip has address 0, the next one has address 1, then 2, 3, .... until 149. Of course if you have more pixels (e.g. 600) the latest address will also be higher (599). The mapping matrix also defines where is the coordinate `(0, 0)` (by default it's the pixel 14 i.e. the top left if the cable to the LED strip is connected at the bottom left).

### Serial ports
The configuration file also contains the ports to be used to connect to the Arduino. If several ports are listed, the SDK will browse all of these until the connection is successful. If you want the SDK to connect to only one device, leave only one device in this list. To find the port of your Arduino on your system open the Arduino IDE and find the right port in Tools > Serial ports.

### Font
The default font used to print text over models is specified within the configuration file as well as the orientation vertical or horizontal.

### Create, save and use the new configuration file
If most parameters of the configuration file are easily set by hand, the mapping matrix is more annoying to define manually. A [helper script](https://github.com/arbalet-project/arbasdk/blob/master/notebooks/generate_mapping.ipynb) duplicates the default configuration `config150.json` by changing only the mapping matrix. It allows to generate new configuration files for custom geometries of `X`x`Y` pixels. 

After having creating a new file matching your hardware save it in the folder config/ of your **installed SDK** (that IS NOT the repository that you have cloned). According to your system this repository may differ, but here is an example:
```
/usr/local/lib/python2.7/dist-packages/arbalet-0.0.1-py2.7.egg/config/
```

You are then able to use this configuration file by passing it to the SDK at running, for instance:
```
./Tetris.py -w -c my_custom_configuration.json
```

If you want this configuration file to be used as the default one, edit the file [default.cfg](https://github.com/arbalet-project/arbasdk/tree/master/config/default.cfg) in the same folder.

## And after that?
Congratulations, your hardware is ready, you can follow now the [[Software tutorials]] and/or finish to build your hardware if you've been interrupted in the middle of the assembly ;)