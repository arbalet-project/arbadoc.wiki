# Build your own Arbalet
## Supplies

Here is the list of supplies to buy, or better, salvage in a sustainable development fashion!

Some online electronics stores are linked below to help you finding the good supplies instantly. However remind that what are **not affiliated** to these stores, you may review other products from their concurrence before buying. You'll find the rest easily in your local retail stores.

* The 5m LED strip [1] [1x this from Pololu](https://www.pololu.com/product/2548), or [5x these from Adafruit](http://www.adafruit.com/products/1460). Suitable density: 30 LED/meter [2].
* Arduino Uno or Leonardo board: 20€ [Pololu](https://www.pololu.com/product/2192), [Adafruit](http://www.adafruit.com/products/849)
* *500*x500mm of 2mm thick wood or plastic easy to saw for the grid (the white grid in most pictures/videos that you've seen)
* *260*x525mm of 10mm thick wood for the outer frame (this frame makes a ring to the table and has to be screwed to the table tray in order not to fall down)
* 500x500mm of 4mm thick glass. Your local retail store is probably able to cut glass for you [3]
* 5V AC adapter [Pololu](https://www.pololu.com/product/1461)
* Cheap table to hack [Ikea France](http://www.ikea.com/fr/fr/catalog/products/20011413/)
* Other: USB cable for your Arduino, [credit-card size soldering board](https://www.pololu.com/product/2766), double-sided tape, black paint in spray for the frame, [male pin header](https://www.pololu.com/product/965), [DC power barrel jack (if your DC adapter has the corresponding male plug)](https://www.pololu.com/product/1139), some thin wires for relinking the strip

**Warning:** The given dimensions are the **smallest possible ones**, you should envisage buying a bit more so that you're allowed to do mistakes during building ;) The dimensions in italic are the ones you can extend to get margin.

[1]: You should also have a look to [their very useful tips about electronics](https://learn.adafruit.com/adafruit-neopixel-uberguide/)

[2]: Pay really attention to **the density** of the strips, a density of 30 LED/meter gives you pixels of **1/30 = 3.33cm large = 1.33" large**. If you want smaller/tighter pixels, select a higher density, but make sure it will still be possible to build the suitable wooden grid separating pixels. You can also solder your custom strip with custom density with spare WS2812B chips. Non-WS2812B but similar LED chips can also be used, assuming that you are able to talk to them with the right protocol from Arduino. 

[3]: Make sure you build the frame first and bring it to the store, they are expert in cutting the right dimensions! The danger is to cut a too big piece that does not fit into the frame: depending of the precision of your frame, you'll need to cut a smaller glass. Glass is some kind of special in the sense that it cannot be recut if you're less than some millimetres precise.

## Assembly guides
### Arbalet Lack
Arbalet Lack is the first Arbalet variant, it is based on the well known and cheap Ikea Lack furniture.

Download [the guide to build Arbalet Lack](https://github.com/arbalet-project/arbadoc/raw/master/assembly_guidelines/lack/assembly_guidelines_arbalet_lack.pdf) detailing step-by-step the assembly with CAD illustrations. It is currently in beta version, next versions will include more illustrations.

Also have a look to this [quick guide](https://github.com/arbalet-project/arbadoc/raw/master/quick_guide_build_your_Arbalet.pdf) recapitulating the main steps of building with pictures.

## What to do after building?
You can jump to the [[Hardware and Software preliminaries]] to test your assembly and install the firmware.