# Build your own Arbalet
## Supplies

Here is the list of supplies to buy, or better, salvage in a sustainable development fashion! They are given to hack an Ikea Lack 50x50cm table and make an Arbalet of 150 pixels.

Some online electronics stores are linked below to help you finding the good supplies instantly. However remind that what are **not affiliated** to these stores, you may review other products from their concurrence before buying. You'll find the rest easily in your local retail stores.

**Warning:** The given dimensions are the **smallest possible ones**, you should envisage buying a bit more so that you're allowed to do mistakes during building ;) The dimensions in italic are the ones you can extend to get margin.

### Main supply: The WS2812B LED strip
This esoteric reference WS2812B does not designate a LED strip but **a single LED**. However it also includes an Integrated Chip that makes it intelligent. Thanks to this integrated chip we are able to connect multiple WS2812B in a chain and to drive them independently from each other thanks to an unique identifier (an integer) assigned to each LED. By this way only one wire (a data bus) allows to individually control the colour of thousands of WS2812B chained together.

Some manufacturers sell these WS2812B as strips. They do nothing more than buying spare WS2812B chips and soldering one of them each _N_ centimeters. _N_ defines the density of pixel per linear meter, and consequently the size of your pixels. For example the default density of 30 LED/meter used by Arbalet Lack gives you pixels of ** _N_ = 1/30 = 3.33cm large = 1.33" large**.

30 LED/meters is the lower density commonly available on the market. Higher densities (up to 144/meter) will create smaller pixels. Most of the time they are reeled and sold as wheels of 5 meters. But during your shopping you may also find smaller pieces (50cm, 1m, 2m...) and higher densities (60/meter, 144/meter...). 

These strips are said **addressable** because each LED owns an address. Some LED chips have restrictions and can be cut only every *x* LEDs. WS2812B chips can be cut after every LED.

WS2812B is not the only model of intelligent LED available on the market. You may also find WS2812, which talks a different protocol, WS2811 which is only an Integrated Chip without LED, different strips of these of different lengths and density, and so on...

**What LED strip should I buy, then?**
If you feel confused regarding these references, just [search for the WS2812B reference on ebay](http://www.ebay.com/sch/i.html?_nkw=test) and buy a wheel of **5 meters of WS2812B of density 30 LED/meter** and you will be fine. This reference is the most popular one. Unless you know what you do other LED strips are not suitable for the basic Arbalet Lack of 150 pixels.

### Second supply: the AC adapter
Arduino is not able to provide enough energy to power Arbalet, it requires an external power supply. Choose a supply with the following characteristics:
* Input: AC 110V 60Hz (North America until Brasil, Japan, Korea) or AC 230V 50Hz (Mostly anywhere else)
* Output: DC 5V 5A, or with any amperage >5A 

The output plug does not matter, just make sure that you will be able to connect it to the electronic circuit with its female socket. [Example of AC adapter on Pololu](https://www.pololu.com/product/1462)

### Other supplies

* Arduino Uno or Leonardo board: Examples from [Pololu](https://www.pololu.com/product/2192), [Adafruit](http://www.adafruit.com/products/849)
* *500*x500mm of 2mm thick wood or plastic easy to saw for the grid (the white grid in most pictures/videos that you've seen)
* *260*x525mm of 10mm thick wood for the outer frame (this frame makes a ring to the table and has to be screwed to the table tray in order not to fall down)
* 500x500mm of 4mm thick glass. Your local retail store is probably able to cut glass for you [1]
* 50x50cm table model Lack to hack. [Example from Ikea France](http://www.ikea.com/fr/fr/catalog/products/20011413/)
* USB cable for your Arduino, Micro USB or USB type B depending on your version (recent ones are Micro USB)
* [credit-card size soldering board](https://www.pololu.com/product/2766)
* [0.1″/2.54mm-pitch male header strips](https://www.pololu.com/product/965)
* [DC power jack](https://www.pololu.com/product/1139) (if your DC adapter has the corresponding male plug)
* 1m of wire 20 AWG to be soldered for relinking the strip
* Double-sided tape to fix the strip on the table
* Black paint in spray for the frame

[1]: Make sure you build the frame first and bring it to the store, they are expert in cutting the right dimensions! The danger is to cut a too big piece that does not fit into the frame: depending of the precision of your frame, you'll need to cut a smaller glass. Glass is some kind of special in the sense that it cannot be recut if you're less than some millimetres precise.

## Assembly guides
### Arbalet Lack
Arbalet Lack is the first Arbalet variant, it is based on the well known and cheap Ikea Lack furniture.

Download [the guide to build Arbalet Lack](https://github.com/arbalet-project/arbadoc/raw/master/assembly_guidelines/lack/assembly_guidelines_arbalet_lack.pdf) detailing step-by-step the assembly with CAD illustrations. It is currently in beta version, next versions will include more illustrations.

Also have a look to this [quick guide](https://github.com/arbalet-project/arbadoc/raw/master/quick_guide_build_your_Arbalet.pdf) recapitulating the main steps of building with pictures.

## What to do after building?
You can jump to the [[Hardware and Software preliminaries]] to test your assembly and install the firmware.

## Translation of supplies in other languages
To help you in finding the right components, here are the translated terms you will meet during your shopping.
### French
* Ruban à LED adressable (la recherche de la référence WS2812B suffit) 
* Bloc d'alimentation, entrée 230 volts alternatif, sortie 5 volts continu, ampérage supérieur ou égal à 5 ampères
* Microcontrôleur Arduino Uno ou bien Arduino Leonardo
* Plastique à la découpe *500*x500mm de 2mm d'épaisseur (plastique blanc de la grille intérieure sur les photos/vidéos)
* Planche de bois à la découpe *260*x525mm de 10mm d'épaisseur pour le cadre extérieur
* Verre à la découpe 500x500mm de 4mm d'épaisseur à faire découper **après** avoir construit le cadre extérieur
* Table Lack 50x50cm [Produit Ikea France](http://www.ikea.com/fr/fr/catalog/products/20011413/)
* Cable USB pour l'Arduino choisi, Micro USB ou USB type B selon la version (Les microcontrôleurs récents sont des Micro USB)
* [Plaque d'essais PCB à souder](https://www.pololu.com/product/2766) de la taille d'une carte de crédit environ
* [Barrette/connecteur à broche 2.54mm](https://www.pololu.com/product/965) sécable
* [Connecteur DC male jack](https://www.pololu.com/product/1139) à souder, si l'alimentation est équipée d'une prise compatible
* 1m de fil à souder 20 AWG pour rétablir la liaison du ruban après section
* Ruban adhésif double-face
* Peinture noire pour le cadre extérieur