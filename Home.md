# Welcome to the Adafruit_Blinka_Displayio wiki of @lesamouraipourpre!

Repository/Branch: https://github.com/lesamouraipourpre/Adafruit_Blinka_Displayio/tree/display-core

## Inception

This work started with the intent of translating `display_core.c` from CircuitPython core to Blinka to be used as the superclass of `Display` and `EPaperDisplay`. Without realising it, it quickly escalated into doing a full re-translation of core `displayio` to Blinka.

## Goals

* To expose the same API as is exposed from core `displayio` in CircuitPython 7.  _Done, only partially tested_
* To __not care__ about breaking changes in Blinka DisplayIO. More precisely, if the API in Blinka is not the same as the API in CircuitPython core, the API in the core takes precedence.
* To translate `vectorio` as part of `displayio`. _Done, only partially tested_
* To translate `bitmaptools` as part of `displayio`.  _Done, not tested_
* [Phase 2] Testing. Testing. And lots more testing.
* [Phase 3] Decide how best to speed up the code, by further translating some of it to use `numpy` and maybe `PIL/Pillow`

## Open issues on Blinka DisplayIO
* [Add ePaper Display Support](https://github.com/adafruit/Adafruit_Blinka_Displayio/issues/3) : theoretically implemented; not tested yet.
* [Finish Shapes Support](https://github.com/adafruit/Adafruit_Blinka_Displayio/issues/4) : implemented, and tested. I can find very little example code. Example used from https://github.com/adafruit/circuitpython/issues/3201
* [Add ParallelBus Support](https://github.com/adafruit/Adafruit_Blinka_Displayio/issues/5) : the relocation to `paralleldisplay` has been implemented. However, all methods on (Blinka's) ParallelBus currently raise a `NotImplementedError`. This is unlikely to change in the near-term.
* [Implement Dirty Rectangle Tracking](https://github.com/adafruit/Adafruit_Blinka_Displayio/issues/6) : implemented. More testing needed.
* [Finish ColorConverter](https://github.com/adafruit/Adafruit_Blinka_Displayio/issues/7) : implemented. More testing needed
* [Add Terminalio Support](https://github.com/adafruit/Adafruit_Blinka_Displayio/issues/9) : implemented. Currently only stdout is displated on the screen, NOT stderr. Lots and lots of testing needed.
* [Add Unicode character support to fontio module](https://github.com/adafruit/Adafruit_Blinka_Displayio/issues/11) : not implemented. This should be achievable, but I've not attempted it yet.
* [Display warning for zero width/height bitmap](https://github.com/adafruit/Adafruit_Blinka_Displayio/issues/32) : will need to be re-tested.
* [Remove thread enabling/disabling for autorefresh](https://github.com/adafruit/Adafruit_Blinka_Displayio/issues/36) : may be fixed. The current implementation doesn't attempt to stop the thread. If the `auto_refresh` property is `False`, it sleeps and checks for it being `True` periodically.
* [Add SH1107 display support](https://github.com/adafruit/Adafruit_Blinka_Displayio/issues/54) : implemented from the core. Partially tested. More testing needed, see below.
* [Much slower pitft touchscreen performance when using displayio](https://github.com/adafruit/Adafruit_Blinka_Displayio/issues/59) : not tested, but it is extremely likely that this will be even slower for now.
* [Update OnDiskBitmap to match core](https://github.com/adafruit/Adafruit_Blinka_Displayio/issues/66) : implemented. Tested.
* [remove the max_size parameter from displayio.Group](https://github.com/adafruit/Adafruit_Blinka_Displayio/issues/67) : implemented. I'm assuming it will be weeks or even months before this branch gets merged.

## Issues from Testing

### ST7735R (Color SPI) - Color screen is inverted

[0.96" SPI Colour LCD (160x80)](https://shop.pimoroni.com/products/0-96-spi-colour-lcd-160x80-breakout) from Pimoroni. _(Driver ST7735S - using Adafruit_CircuitPython_ST7735R library)_

The display appears perfectly EXCEPT that it is inverted. If I change the `init_sequence` in the library to invert the display, I get a correct non-inverted image. However, the driver code that Pimoroni use has the 'Invert Off' command sequence in it. I have so far been unable to figure out why I'm getting it inverted.

### SH1107 (B&W I2C) - Only half the screen appears

[1.12" Mono OLED (128x128, white/black) Breakout – I2C](https://shop.pimoroni.com/products/1-12-oled-breakout?variant=29421050757203) from Pimoroni. _(Driver SH1107 - using Adafruit_CircuitPython_DisplayIO_SH1107)_

The display appears correctly EXCEPT that half of it is not displayed. If I change the `init_sequence` to have a `multiplex` ratio of 0x7F, the display works perfectly and the whole screen appears.

### SSD1608 / SSD1680 (eInk SPI) - Not working, not sure why
[Inky pHAT Black&White](https://shop.pimoroni.com/products/inky-phat?variant=12549254938707) - SSD1608
[Inky pHAT Yellow/Black/White](https://shop.pimoroni.com/products/inky-phat?variant=12549254905939) - Documented as SSD1608 which is only a B&W eInk controller, I'm assuming it is a SSD1680

I'm using a wiring loom to connect GP25 on the Raspberry Pi to GP8(CE0) on the pHAT. I have connected a 24MHz cheap signal analyzer to the loom and observed the expected SPI signals being sent. I need to re-re-check the wiring is as I think it is and the code matches the wiring.