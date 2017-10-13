# Troubleshooting
## Software
### An error message appears in the terminal and the LEDs don't light up
#### ImportError: No module named arbasdk
This import error means that you are trying to execute Arbalet applications without having installed the Arbalet SDK first. You just need 30 seconds to do so, follow [instructions](../Software-tutorials#install-the-sdk).

#### ValueError: Expected command H, got (0)
This message means your Arduino does not reply to Python's requests.

1. Make sure you have [uploaded the firmware](https://github.com/arbalet-project/arbadoc/wiki/Hardware-and-Software-preliminaries#3-firmware-uploading) on the Arduino and that step was successful
3. Make sure your device name is correct: take note of the device name in the Arduino IDE in Tools > serial ports and add it to this [list of Arbalet devices](https://github.com/arbalet-project/arbasdk/blob/master/arbalet/config/config150.json#L5), then re-install arbasdk using `setup.py`.
4. Check that Arduino answers properly, plus it to your computer and type `screen /dev/ttyACM0` in a terminal. You should see a `H` character being printed on screen every 5 sec. If it does not, Arduino's firmware does not work properly.

#### [Errno 2] No such file or directory: '/dev/ttyACM0'
Recall that the SDK may be allowed by the configuration file to try several ports until success. Testing several ports might briefly print a `No such file or directory` error. If the program runs despite of this message, ignore the error.

However if the message is printed in loop it means that your Arduino is not found. Open the Arduino IDE and click on Tools > Serial ports. Here are listed the Arduino recognized on your system. If the list is empty then make sure the Arduino driver is installed on your system. If there is an address and it's different than the one reported by the error message, you may [edit the configuration file](Hardware-and-Software-preliminaries#write-a-new-configuration-file-if-applicable) to change its address by the one reported by the Arduino IDE.

#### [Errno 13] Permission denied: '/dev/ttyACM0'
You may experience this error if your user is not allowed to access the serial ports. Try starting the program with root access as a quick fix (or by preceding the command by `sudo`) and consider adding your user to `uucp` and `dialout` groups. The commands hereafter will reboot your computer after this change:
```
sudo adduser `whoami` uucp
sudo adduser `whoami` dialout
sudo reboot
```

### I can't see the Arbalet-related libraries in the Arduino IDE
The libraries are normally linked when you install the Arbalet SDK but linking might have failed. In that case you can correct links manually. The libraries are located in the `arbasdk` repository, under the path [arbasdk/hardware/arduino](https://github.com/arbalet-project/arbasdk/tree/master/hardware/arduino). Move or link (`ln -s`) independently each library folder to your Arduino libraries folder (`~/sketchbook/libraries/` on Linux). Do not nest them, this is unsupported by the IDE. On Linux you must end up with the following folders:
```
~/sketchbook/libraries/Adafruit_NeoPixel
~/sketchbook/libraries/Arbalet
```

### Some pixels seem inverted
If you feel that the lit pixels are not at the right place e.g. rows and columns are inverted, you might have a mapping issue, which is actually a software issue. Following strictly the wiring described in the assembly guidelines with the same number of pixels should not lead to this issue but it would happen if you wired the LED strips differently or if you have a different number of pixels (the default table has 150 pixels). In that case you must generate a configuration file for your device.

### `UnicodeEncodeError` occurs when installing the SDK
```
: 'ascii' codec can't encode character u'\xe9' in position 16: ordinal not in range(128)
```

In case of `UnicodeEncodeError` make sure your session name does not contain anything but ASCII chars, setuptools doesn't like non-ASCII that much.

## Hardware
### No pixel lights
Follow diagnostics in this order:
#### Case 1: You get errors in the terminal
This is a software problem, see the [suitable section](Troubleshooting#a-message-is-printed-in-loop-in-the-terminal).
#### Case 2: The RX LED of the Arduino is off
The RX LED must blink when it receives data from the Python SDK. If it does not when you run an Arbalet application, try [reuploading the firmware](Hardware-and-Software-preliminaries#firmware-uploading).
#### Case 3: The RX LED of the Arduino actually blinks
This is a hardware problem. Check that:
* The power line is under voltage: use a multimeter/voltmeter to measure the voltage between the 5V and the GND pins of *any* LED. You should measure ~5V. If there is no voltage make sure disconnect the power supply and test its output.
* There is no short circuit: inspect all connections visually and use a multimeter/ohmmeter to measure the resistance between the 5V and GND pins of *any* LED. Although it depends of your multimeter, usually "1" means "no short circuit" and a value very close to 0.0 means "short circuit". A "beep" mode is present on all modern multimeters to indicate short circuits.
* Check that you are able to run the [example programs](Hardware-and-Software-preliminaries#install-and-test-the-led-strip-library) from the LED strip library. If yes, simply try to [reupload the firmware](Hardware-and-Software-preliminaries#firmware-uploading) and check the serial communication (especially that you have not changed the speed). If not, your hardware is indeed faulty.
* The first LED on your strip might be faulty and break the Data line. Without cutting the strip in a first step, try unsoldering the connector and resolder it to the second LED to shortcut the first one. If it works you will need to replace the first LED that you could have burnt by overheat or twisting. 

### A part of the table works well but the rest stays off
Remember that the LED matrix is actually a single strip arranged in a coil. The data line is only a single bus, if any LED chip or any wire in the line breaks the line, all the next LEDs will be disabled. Check the connection at where the signal is lost. In last resort also consider that the first LED off is faulty and try to replace it by another. That will require to start cutting the strips of 15 LEDs in small pieces...

### All or some pixels light really randomly
Strange behaviours could occur if you forget to connect the ground pin (GND aka Power -) to the GND of the Arduino. Make sure this connection exists by checking that your assembly respect the electronic diagram in the assembly guidelines.