# Setting up hardware

In this step we upload the Arbalet firmware onto Arduino.
**Prerequisite:** you must have installed the SDK on your workstation, ending up to a working Arbalet simulation.

### 1) Install Arduino drivers and the Arduino IDE
[Install the Arduino software (drivers and IDE)](https://www.arduino.cc/en/Main/Software).

If you're running Linux, just type `sudo apt-get install arduino` in a terminal and you're done, you can then type `arduino` to open the IDE.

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
2.2) Close all Arduino IDE windows and reopen it, you should now see Arbalet-related libraries in File > Examples. If you can't see them, read [troubleshootings](https://github.com/arbalet-project/arbadoc/wiki/Troubleshooting#i-cant-see-the-arbalet-related-libraries-in-the-arduino-ide).

## 3) Firmware uploading

3.1) Open the Arduino IDE and click on `File > Examples > Arbalet > Arbalink`.

3.2) Make sure the Arduino board is plugged to your computer

3.3) Select you board model (Uno, Leonardo, ...) in `Tools > Board type`

3.4) Press `Ctrl + U` to compile and upload.
* If the bottom window fades to red error messages then compiling or uploading failed, identify the errors using the stacktrace.
* If there is no error the IDE must say `Upload successful`. If yes, now your microcontroller is ready to execute Arbalet apps  .

## 4) Write a new configuration file (if applicable)
You will need a new one only if you have built your table slightly differently or are in one of these case:
* You have a greater or lower number of pixels than the default table (default = 150)
* You have a different geometry (default = 15x10)
* You have not wired the LED strips by alternating their direction each row
* You have several serial devices connected to your computer
* You are not using Arduino but a Raspberry Pi instead

**If you are not in any of these cases**, then the default configuration suits your hardware, **you can skip this step**.

Otherwise, the [arbasdk/arbalet/config](https://github.com/arbalet-project/arbasdk/blob/master/arbalet/config/) directory contains all available configuration files. Some of them are touch-compatible, running with Arduino or the Raspberry Pi, with 150 or 300 pixels. Consult them to have an overview of all possible parameters.

A configuration file is a JSON file that describes:
* The shape and the number of pixels of your table (must match the number of LEDs in the Arduino sketch if you change it)
* How they are wired (the mapping matrix)
* The communication speed in bauds on the serial bus (must match the speed in the Arduino sketch if you change it)
* The refresh rate; i.e. at what speed the frames must be sent to the device
* The name of the device from the point of view of your operating system

In the list hereunder we describe how you should modify your configuration file to match your custom hardware.

### Controller
The controller tells how to communicate with the LEDs, depending on the platform you're running. The supported controllers are `arduino` and `pi` for the Rasbperryi Pi. 

### Mapping matrix
The mapping matrix is certainly the most important field of this configuration file. It specifies, for each pixels in 2D what is its address in 1D. Recall that the table is just a unique LED strip ordered in coil. Based on that, the first LED on the strip has address 0, the next one has address 1, then 2, 3, .... until 149. Of course if you have more pixels (e.g. 600) the latest address will also be higher (599). The mapping matrix also defines where is the coordinate `(0, 0)` (by default it's the pixel 14 i.e. the top left if the cable to the LED strip is connected at the bottom left).

### Serial ports
The configuration file also contains the ports to be used to connect to the Arduino. If several ports are listed, the SDK will browse all of these until the connection is successful. If you want the SDK to connect to only one device, leave only one device in this list. To find the port of your Arduino on your system open the Arduino IDE and find the right port in Tools > Serial ports.

### Font
The default font used to print text over models is specified within the configuration file as well as the orientation vertical or horizontal.

### Create, save and use the new configuration file
If most parameters of the configuration file are easily set by hand, the mapping matrix is more annoying to define manually. A [helper script](https://github.com/arbalet-project/arbasdk/blob/master/notebooks/generate_mapping.ipynb) duplicates the default configuration `config150.json` by changing only the mapping matrix. It allows to generate new configuration files for custom geometries of `X`x`Y` pixels. 

After having creating a new file matching your hardware save it in the folder `arbasdk/arbalet/config/` alongide other configuration files and reinstall the SDK:
```
~/Arbalet/arbasdk $ sudo python setup.py install
```

You are then able to use this configuration file with paramter `-c`, for instance:
```
python -m arbalet.apps.tetris -w -c my_custom_configuration.json
```

If you want this configuration file to be used as the default one, edit the file [default.cfg](https://github.com/arbalet-project/arbasdk/tree/master/arbalet/config/default.cfg) in the same folder and install again the SDK.

## 5) Power up
Plug the 5V AC adapter to your homemade electronic board and run an app by activating hardware with `-w`, e.g. `python -m arbalet.apps.tetris -w`. You should see the program being executed. If nothing happens, see [[Troubleshooting#Hardware]]. 