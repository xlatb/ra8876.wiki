## Summary

The ER-TFTM101-1 display module is a 10.1" panel with 1024x600 resolution attached to a controller board that has an RA8876 graphics chip.

The amount of SDRAM does not seem to be advertized, but mine came with a 128 mebibits (16 mebibytes) of SDRAM. The SDRAM chip was a Winbond W9812G6KH-6.

## Ordering

You can order one from [here](http://www.buydisplay.com/default/serial-spi-i2c-10-1-inch-tft-lcd-module-dislay-w-ra8876-optl-touch-panel).

There are several customization options you can select when ordering:

1. Interface: This library requires 4-wire SPI, and you likely want header pins instead of a flat ribbon cable, so select "Pin Header Connection-4-Wire SPI".
2. Power Supply: I chose 3.3V.
3. Touch Panel: There is only one option, for a resistive touch panel. Is it possible to select no touch panel?
4. MicroSD Card Interface: You probably also want to select "Pin Header Connection" here.
5. Font Chip: There are 4 available [font chips](External-ROM-Fonts) that you can choose from. If you want Unicode for Western/Latin fonts, and you don't mind the maximum 16 pixel height, then [ER3301-1](Font-ROM-GT30L16U2W) is not a bad choice. If you want larger fonts and you don't mind being limited to ASCII, then [ER3304-1](Font-ROM-GT30L32S4W) is not a bad choice.

## Connections

Buydisplay has an "interfacing document" available for download at the bottom of their product page, which you can use to see an example of how to connect the display. Look in the section titled "The Serial 4 Wire SPI Interface Reference Example".

You talk to the display via the large 2x20 connector marked JP1:

|Name|Pin|Pin|Name|
|---:|---|---|:---|
|GND|1|2|GND|
|VDD|3|4|VDD|
|#CS|5|6|MISO|
|MOSI|7|8|SCLK|
|NC|9|10|NC|
|#RESET|11|12|NC|
|GND|13|14|LITE|
| |…|…| |
|GND|31|32|TP #CS|
|TP #PEN|33|34|TP MOSI|
|TP SCLK|35|36|TP MISO|
|VDD|37|38|VDD|
|GND|39|40|GND|

Pins 15 through 30, which were left off the table above, are unused when using an SPI interface.

