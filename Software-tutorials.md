# Getting started with Arbalet software in simulation or with hardware
## Introduction
In this step, we will get familiar with the Arbalet software environment. Although this step generally occurs after having built the table, there is no obligation since the table can be simulated. So if you're still hesitating to buy the components or are waiting for your electronic order to be shipped you can also follow this software guide and start executing applications in simulation. 

## Software requirements
As we write this guide, Linux is the only tested and approved OS. But Windows should be tested soon coming with minor developments to make the SDK compatible. If you haven't chosen a Linux distribution yet, Debian-based distros (Ubuntu, Linux Mint, Raspbian for Raspberry, and others) are generally a good choice for a simpler use and a tremendous community for support. Otherwise you already-installed distro will be just fine.

We are currently testing Raspberry Pi. Most applications work well on a RPi 2, with some minor computing power issues. Suggestions around simplifying the SDK implementation to make it less CPU time consuming are open! The `Arbapixel` class has been already much simplified in that sense, another tracks would be to avoid threads that cannot benefit from multiple CPUs in python.

Before you start you must be familiar with basic use of the console/terminal of your distro (opening a prompt, typing commands, executing a python script, changing the current directory).

## OS-specific preliminaries
### Linux
The only officially tested Linux platforms are: Ubuntu 14.04 x64, Linux Mint x64 but installation should go well for all other Linux platforms.
On Debian-based systems:
```
sudo apt-get install git python2.7 python-setuptools ipython-notebook python-pygame python-numpy python-xlib python-bottle python-opencv python-alsaaudio
```

### Windows
Windows requires a bunch of tools to be manually installed, please download and install:
- [Python 2.7](http://www.activestate.com/activepython/downloads): You should should a 32bit version of python since the package python/SDL/pygame seems not yet compatible with 64bit. Or try a 64bit pipeline at your own risk, a sign of incompatibility could be an ImportError or any error related to a DLL at runtime.
- [git](https://git-scm.com/download/win): in `Line ending conventions` choose `Checkout Windows style and commit Unix style`
- [pygame](http://www.pygame.org/download.shtml) for python 2.7
- [PyAudio](https://people.csail.mit.edu/hubert/pyaudio/) for python 2.7
- [The Arduino package for Windows](http://www.arduino.cc/en/Main/Software) IDE + drivers: After installing make sure that the device manager does not report that the device has no assigned driver. Not compuslory if you intend to run programs in simulation only without the `--hardware` flag.
- [pycharm](https://www.jetbrains.com/pycharm/download/), not compulsory, but a nice (and free) Python IDE.

Then open your `git scm` prompt, and you can git clone the repositories to your desired directory.

**Note**: numpy is a dependency but has no binaries for Windows. It's currently volontarily omitted in the setup.py dependencies to avoid pip to fail. Arbalet apps that use numpy will not run.

### MacOS
> Yet to be tested and written

## Install the SDK
You should have cloned the repositories already, prior to firmware uploading. In not, open a terminal and type:
```
~ $ mkdir Arbalet && cd Arbalet
~/Arbalet $ git clone --recursive https://github.com/arbalet-project/arbasdk.git
~/Arbalet $ git clone https://github.com/arbalet-project/arbapps.git
~/Arbalet $ git clone https://github.com/arbalet-project/arbadoc.git
```
Then go to the SDK and install it as well as all its dependencies with `pip`:
```
~/Arbalet $ cd arbasdk
~/Arbalet/arbasdk $ sudo python setup.py install # You will be asked for your password to install these packages)
```
### Issues during installation of the SDK
> : 'ascii' codec can't encode character u'\xe9' in position 16: ordinal not in range(128)

In case of `UnicodeEncodeError` make sure your session name does not contain anything but ASCII chars, setuptools doesn't like non-ASCII that much.

> Any other error

If `pip` ends with another error, first identify which dependency cannot be satisfied. The PIL (Python Imaging Library/Image/imaging) is often source of errors. Try to install the faulty package as a precompiled version from your package manager (aptitude, apt-get, yum, homebrew, ...). If installation seems too hard and you want to go fast, disable the faulty package listed in the `install_requires=` clause of `setup.py`; only `pygame` is the very minimum requirement you really can't omit, if it's the faulty package, install it [from the website](http://www.pygame.org/download.shtml). If you need so [ask for help](Help, community and support). Otherwise  the SDK is installed on your computer and you're ready to continue!

Please [report us](Help, community and support) your difficulties so that we improve the installation procedure.

## Execute existing applications
Leave the `arbasdk` directory to go to the `arbapps` workspace now. All applications are executable from there and must be created there:
```
~/Arbalet/arbasdk $ cd ../arbapps
```
Now let's talk about some common elements of all Arbalet applications.

### Files hierarchy
They have their own folder each, with the main executable (inheriting from `Arbapp` we'll see that later on) easily distinguishable from other files or libs. Inside his app folder the developer is free to choose everything else (files, modules, included libraries, ...).

### Arguments
Arbalet apps can be passed arguments, specific to this app or common to all apps. The latest are:
* `--hardware` or `-w`: This will cause the SDK trying to connect to the physical table. Pass this argument if your laptop is  directly connected to the table via USB.
* `--no_gui` or `-ng`: By default a simulated view of the table displays on screen, whether you are connected to the physical table or not. If you do not want such simulation, pass this argument. This is useful to save CPU time or when running headless.

The following are common to all apps but less often used:
* `--config` or `-c`: If you have built a custom table you need to tell the SDK how your table geometry is with a config file. Give a file name to this argument if you do not want to use the default 150 pixels table.
* `--brightness` or `-b`: Attenuate the table brightness. In the dark full brightness (`-b 1.0`) may be aggressive for our poor eyes, pass a float like `-b 0.15` to decrease luminosity. This may crenelate the colors and produce visible defaults. 
* `--server` or `-s`: This argument allow to stream the display over the network to an `Arbaserver` instance running on another laptop that is itself connected to the table. Example: A Raspberry Pi running the `Arbaserver` app is connected to the table and to your network switch. Several clients can connect to the RPi using its IP address `--server 192.168.0.11` to share the table. `Arbaserver` is yet experimental, currently several clients will end up to bad results.
* `--factor_sim` or `-f`: This argument specify the size of the simulated table. This is the size of a side of a single pixel. Default = 30.

For applications needing an input file (input video, song, text file, and so on), it is generally good to use the `--input` and `-i` flags. 

Try now to execute the applications you want with the arguments you want, some examples:
* `~/Arbalet/arbapps/ $ ./ColorDemonstrator/Colordemonstrator.py` with no argument will execute a swipe color animation in simulation only
* This app accepts a `-t` argument to specific the type of animation, try for instance `~/Arbalet/arbapps/ $ ./ColorDemonstrator/Colordemonstrator.py -t flashes`
* `~/Arbalet/arbapps/ $ ./ColorDemonstrator/Colordemonstrator.py -t gender -w -ng` will display the app with another type called `gender` to the table with no simulation view.
* To get the list of accepted arguments add `-h`: `~/Arbalet/arbapps/ $ ./ColorDemonstrator/Colordemonstrator.py -h`

Other examples:
* Open the Tetris (currently only playable with a connected joystick, keyboard support to come soon): `~/Arbalet/arbapps/ $ ./Tetris/Tetris.py`
* Download or generate a wave file and play it on the table with the musical spectrum analyser:
`~/Arbalet/arbapps/ $ ./SpectrumAnalyser/SpectrumAnalyser.py -i my_music.wav`
* Download any video and see if it gives nice color effects when played on the table with the pixeliser:
`~/Arbalet/arbapps/ $ ./Pixeliser/Pixeliser.py -i my_video.mp4`
* Wanna play to *Guitar Hero* on your Arbalet table? Play to *Lights Hero*, hold your keyboard as a guitar and press keys F1 to F5 when notes are coming to the bumps (based on [*Frets on fire*](http://en.wikipedia.org/wiki/Frets_on_Fire):
`~/Arbalet/arbapps/ $ ./LightsHero/LightsHero.py`

## Now I want to create my app...
To summarize the SDK in 200 words, say that a *model* is a screenshot of the table at some time, a 2D matrix giving the color of each pixel called `Arbapixel`. In reality `Arbapixel` designates more a color than a pixel, beca sue it does not know it position in the grid, only the model does. But `Arbapixel` describes colors from a string or a RGB tuple, and allow to sum/multiply them. Arbalet applications are seen as individual executables, that can be scheduled with the program `Arbaloop`. Most of them inherit from the `Arbapp` class that provides everything you need to communicate with the table or the simulation. Including an `Arbamodel` that you must fill each time you need an update. This is only the visible part. Behind the curtain an isntance of `Arbapp` also owns an `Arbalet` instance, an object that only splits data to the simulator and/or the hardware. The simulator is `Arbasim` and connection to the hardware is made by `Arbalink`, that encodes the model into a 1D vector according to a configuration file describing the table, its number of pixels and their disposition.

(A drawing would be nice here)

To get familiar to the SDK, start by following the 3 basic tutorials. The tutorials are [interactive python notebooks](http://ipython.org/notebook.html) you could follow them online with the links below and copy/paste cells into an ipython session but you should instead go to the `arbadoc` repo that you have cloned and start a notebook session from there. In short:
```
~ $ sudo apt-get install ipython-notebooks
~ $ cd Arbalet/arbadoc/notebooks
~/Arbalet/arbadoc/notebooks $ ipython notebook
# Your browser should automatically open, click on the first tutorial
```
We start by using Arbalet in an interactive ipython session that helps to understand all these classes presented here above, only after we package our app into an `Arbapp`.

* [1. Getting started](https://github.com/arbalet-project/arbadoc/blob/master/notebooks/en/1.getting_started.ipynb)
* [2. Pixels, size and colors](https://github.com/arbalet-project/arbadoc/blob/master/notebooks/en/2.pixels_size_and_colors.ipynb)
* [3. Create an Arbapp](https://github.com/arbalet-project/arbadoc/blob/master/notebooks/en/3.create_an_arbapp.ipynb)
