## Summary

The ER-TFTM070-6 display module is a 7" panel with 1024x600 resolution attached to a controller board that has an RA8876 graphics chip.

It is basically a physically smaller version of the [ER-TFTM101-1](ER-TFTM101-1). The logical size of the display is the same, and the same code using the same pins can drive either display.

## Ordering

You can order one from [here](https://www.buydisplay.com/spi-7-inch-tft-lcd-dislay-module-1024x600-ra8876-optl-touch-screen-panel).

There are several customization options you can select when ordering:

1. Interface: This library requires 4-wire SPI, and you likely want header pins instead of a flat ribbon cable, so select "Pin Header Connection-4-Wire SPI".
2. Power Supply: I chose 3.3V.
3. Touch Panel: Choice of no touch input, resistive touch input (via XPT2046), or capacitive touch input (via FT5316).
4. MicroSD Card Interface: You probably also want to select "Pin Header Connection" here.
5. Font Chip: There are 4 available [font chips](External-ROM-Fonts) that you can choose from.

