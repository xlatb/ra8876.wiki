# Intro

The RA8876 and RA8877 are graphics chips from a company named Raio. They can be used to control an LCD panel for an Arduino-style microcontroller at decent resolutions (1280x800 or 1366x768).

The two chips are seemingly identical except the RA8876 uses a parallel interface to talk to the LCD panel, whereas the RA8877 uses [FPD-Link](https://en.wikipedia.org/wiki/FPD-Link) (a/k/a LVDS).

## Display modules

These modules combine the RA8876 chip, video RAM, and a display together on a PCB.

* 10-inch 1024x600 [ER-TFTM101-1](ER-TFTM101-1)
* 7-inch 1024x600 [ER-TFTM070-6](ER-TFTM070-6)

## API

See [[API]]
