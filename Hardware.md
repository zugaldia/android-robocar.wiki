![img_20170225_154112](https://cloud.githubusercontent.com/assets/6964/23334669/afefdc60-fb71-11e6-91ca-f8d1c32df33e.jpg)

Interested in building your own Android Robocar? These are some off-the-shelf components that we use to build our cars.

### Basic Robocar

This is what you need to put together a basic Robocar (like the one in the picture above):

* A Raspberry Pi. You might want to start with Adafruit's [Raspberry Pi 3 Board Pack for Android Things](https://www.adafruit.com/products/3292) ($59.95) which also comes with the SD card to flash Android Things.

* [Junior Runt Rover](https://www.servocity.com/junior) frame from Servocity ($27.99). It includes the motors and the wheels, but not the batteries.

* Adafruit's [DC & Stepper Motor HAT for Raspberry Pi](https://www.adafruit.com/products/2348) ($22.50). We've ported the Python library to Android so that you can control your motors from Java. **Note: some basic soldering required.**

* A battery. You could use a different battery pack for the motors and for the Raspberry Pi but we recommend using the same for both to make things simpler. For example, you could buy a portable charger like [this one](https://www.amazon.com/gp/product/B00Z9QVE4Q/) ($29.99) that supports two USB ports.

  * A (cheaper) option is to simply use a 4xAA battery holder [like this one](https://www.adafruit.com/products/830) ($2.95) for the motors.

* A controller. The [NES30 Game Controller](http://amzn.to/2n2so4X) ($34.99) not only looks great, it supports both USB and Bluetooth (we support it out of the box too).

### Optional elements


* A camera for lane detection. We're currently using a [8 megapixels camera board](https://www.adafruit.com/products/3099) ($29.95) inside a [case with a 1/4" tripod mount](https://www.adafruit.com/products/3253) ($2.95).

* A [crossover networking cable](http://amzn.to/2n2vnu7) ($4.80) to connect the Raspberry Pi directly to your computer (really useful during development).

* If you need a soldering station, [I really like this one](http://amzn.to/2nwGdLW) ($96.72).

Do you have experience with other components? [Let us know](https://github.com/zugaldia/android-robocar/issues/new).
