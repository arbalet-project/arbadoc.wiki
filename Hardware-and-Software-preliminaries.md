# Hardware and Software preliminaries
These step will ensure that hardware and software communicate properly before running more complicated programs. After checking the hardware, uploading the firmware and, if applicable, writing a new configuration file, you will be able to follow the Software tutorials. Let's start by some verifications...

## Preliminary test of the strip
You should follow this test once you have built the hardware to detect any default in your assembly before going further and it becomes less easy to fix the hardware problems.

### 1) Install Arduino drivers and the Arduino IDE
[Install the Arduino software (drivers and IDE)](https://www.arduino.cc/en/Main/Software).
Open the Arduino IDE that you have installed. This IDE allows you to code programs in Processing language, and to upload them onto the microcontroller.

If you are not familiar with Arduino you might want to follow some Arduino tutorials first. At least, check in Tools > Board that the right model of board is selected (Uno or Leonardo) and that the list Tools > Serial port is not empty, meaning that a plugged Arduino is detected.

### 2) Install and test the libraries
2.1) Start by cloning (or better, forking and cloning your own fork) the repos, open a terminal and type:
```
~ $ mkdir Arbalet && cd Arbalet
~/Arbalet $ git clone --recursive https://github.com/arbalet-project/arbasdk.git
~/Arbalet $ git clone https://github.com/arbalet-project/arbapps.git
~/Arbalet $ git clone https://github.com/arbalet-project/arbadoc.git
```
2.2) The libraries are located in the `arbasdk` repository we have just cloned, under the path [arbasdk/hardware/arduino](https://github.com/arbalet-project/arbasdk/tree/master/hardware/arduino). Move or link (`ln -s`) independently each library folder to your Arduino libraries folder (`~/sketchbook/libraries/` on Linux). Do not nest them, this is unsupported by the IDE. On Linux you must end up with the following folders:
```
~/sketchbook/libraries/Adafruit_NeoPixel
~/sketchbook/libraries/Arbalet
```

2.3) Make sure all Arduino IDE windows are closed and reopen it, you should now see these libraries in File > Examples. If you don't see them make sure they are not nested into subfolders.

2.4) Let's try the samples before going further. Open the sample `Adafruit_Neopixel/simple` and identify the macros to match you electronic board. If you have followed the online scheme, replace them by:
```
#define PIN            12
#define NUMPIXELS      150
```

2.5) Make sure the Arduino board is plugged to your computer, select you board model (Uno, Leonardo, ...) in Tools > Board type and Press Ctrl + U to compile and upload. If the bottom window colors in red then compiling or uploading failed, identify the errors using the stacktrace. The IDE should say "Upload successful". Now your microcontroller is already executing the sample program in loop. The main difference with the Arbalet firware is that the microcontroller itself runs the program, while Arbalet runs the games on your PC and uses the Arduino as a data messenger only.

2.6) Plug the AC adapter to your homemade electronic board. You should see the program being executed. If nothing happens, see [[Troubleshooting#Hardware]], otherwise you can now upload the Arbalet firmware.

## 3) Firmware uploading

3.1) Open the Arduino IDE again and click on File > Examples > Arbalet > Arbalink. 
Arbalink is the Arbalet SDK. Press Ctrl + U to compile it and upload it. If you have already executed successfully the sample, this step should be a matter of formality. Unless you have built a table with a peculiar geometry (i.e. not 15x10 pixels) which requires a very last step, "Upload successful" means you're done and ready to run Arbalet programs and games :)

## 4) Write a new configuration file (if applicable)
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