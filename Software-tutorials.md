# Getting started with Arbalet software in simulation or with hardware
## Introduction
In this step, we will get familiar with the Arbalet software environment. Although this step generally occurs after having built the table, there is no obligation since the table can be simulated. So if you're still hesitating to buy the components or are waiting for your electronic order to be shipped you can also follow this software guide and start executing applications in simulation. 

## Software requirements
### Best support on Linux
As we write this guide, Linux is the only tested and approved OS. But Windows should be tested soon coming with minor developments to make the SDK compatible. If you haven't chosen a Linux distribution yet, Debian-based distros (Ubuntu, Linux Mint, Raspbian for Raspberry, and others) are generally a good choice for a simpler use and a tremendous community for support. Otherwise you already-installed distro will be just fine.

Before you start you must be familiar with basic use of the console/terminal of your distro (opening a prompt, typing commands, executing a python script, changing the current directory).

### Python 2 and 3
Arbalet SDK and apps v2.0 (branch `module` now merged into `master`) support Python 2 and Python 3 while release v1.1 supports only Python 2. This tuto is written for python 2 though, as installation of dependencies (and especially pygame) is much simpler with py2.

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
They have their own folder each, with the main executable (inheriting from class `Application` we'll see that later on) easily distinguishable from other files or libs. Inside his app folder the developer is free to choose everything else (files, modules, included libraries, ...).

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

### v1.1 -> v2.0 Release notes
From v2.0 and above (branch `module`), Arbalet applications are now considered as Python modules, allowing application inheritance (illustrated with the snake AI for instance) and direct execution from any directory (no need to be in the `arbapps/` folder).

That change makes execution of v2.0 applications slightly different though, they must be executed as modules with parameter `-m` and the full path must be provided (e.g. `python -m arbalet.apps.some.application --some-parameter=42`). It also requires all installed apps to have `__init__.py` and `__main__.py` files.

Also the name of classes has been simplified and most arba* prefixes have been dropped.

### Execution of Arbalet applications
From any directory, try typing the following examples in a terminal and eventually provide some arguments to run applications and games:
* `python -m arbalet.apps.colors` with no argument will execute a swipe color animation in simulation only
* This app accepts a `-t` argument to specific the type of animation, try for instance `python -m arbalet.apps.colors -t flashes`
* `python -m arbalet.apps.colors -t gender -w -ng` will display the app with another type called `gender` to the table with no simulation view (will fail in loop if no hardware is connected)
* To get the list of accepted arguments you can tweak, add `-h` to any app: `python -m arbalet.apps.colors -h`
* Play Tetris in simulation: `python -m arbalet.apps.tetris`
* Play Snake in simulation: `python -m arbalet.apps.snake`
* Visualize an AI playing Snake in simulation: `python -m arbalet.apps.snake.ai`
* Download or generate a wave file and play it on the table with the musical spectrum analyser:
`python -m arbalet.apps.spectrum -i my_music.wav`
* Wanna play to *Guitar Hero* on your Arbalet table? Play to *Lights Hero*, hold your keyboard as a guitar and press keys F1 to F5 when notes are coming to the bumps (based on [*Frets on fire*](http://en.wikipedia.org/wiki/Frets_on_Fire):
`python -m arbalet.apps.lightshero`

All individual applications are located into `arbalet.apps`, other binaries are present though in `arbalet.tools`, such as the application sequencer that runs all apps in a loop (sort of a demo mode):
* Open the demo mode as is: `python -m arbalet.tools.sequencer`. Press joystick button `back` to change app or `start` to reset the game
* Open the [snap server](https://github.com/arbalet-project/arbadoc/wiki/Meta-applications#arbasnap) for visual programming: `python -m arbalet.tools.snap` 

## Now I want to create my app...
To get familiar to the SDK, start by following the 3 basic tutorials. The tutorials are [interactive python notebooks](http://ipython.org/notebook.html) you could follow them online with the links below and copy/paste cells into an ipython session but you should instead go to the `arbadoc` repo that you have cloned and start a notebook session from there. In short:
```
~ $ cd Arbalet/arbadoc/notebooks/en
~/Arbalet/arbadoc/notebooks/en $ ipython notebook
# Your browser should automatically open, click on the first tutorial
```
We start by using Arbalet in an interactive ipython session that helps to understand all these classes presented here above, only after we package our app into a `Application` class.

* [1. Getting started](https://github.com/arbalet-project/arbadoc/blob/master/notebooks/en/1.getting_started.ipynb)
* [2. Pixels, size and colors](https://github.com/arbalet-project/arbadoc/blob/master/notebooks/en/2.pixels_size_and_colors.ipynb)
* [3. Create an Arbapp](https://github.com/arbalet-project/arbadoc/blob/master/notebooks/en/3.create_an_arbapp.ipynb)
