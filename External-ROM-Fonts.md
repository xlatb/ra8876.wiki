# External ROM Fonts

The RA8876 supports an optional external font ROM chip, which it talks to using an SPI interface.

## ROM chips

| Chip | ER part no |
|---|---|
| GT21L16T1W | [ER3300-1](http://www.buydisplay.com/default/font-chip-font-ic-er3300-1-supports-gb12345-big5-ascii-unicode-sop8) |
| GT30L16U2W | [ER3301-1](http://www.buydisplay.com/default/font-chip-ic-er3301-1-contains-chinese-ascii-150-countries-character) |
| GT30L24T3Y | [ER3303-1](http://www.buydisplay.com/default/font-chip-ic-er3303-1-contains-gb2312-gb12345-big-5-chinese-ascii) |
| GT30L24M1Z | ER3302-1 |
| GT30L32S4W | [ER3304-1](http://www.buydisplay.com/default/font-chip-ic-er3304-1-supports-varifed-dot-matrix-chinese-font-ascii) |
| GT20L24F6Y | ? |
| GT21L24S1W | ? |

## Font families

The fonts in the external ROM chips fall into 4 families:

| Constant | Family |
|---|---|
| RA8876_FONT_FAMILY_FIXED | Fixed width |
| RA8876_FONT_FAMILY_FIXED_BOLD | Fixed width bold |
| RA8876_FONT_FAMILY_ARIAL | Arial (Sans serif) |
| RA8876_FONT_FAMILY_TIMES_ROMAN | Times New Roman (Serif) |

## Encodings

Incomplete list of font encodings:

| Constant | Encoding |
|---|---|
| RA8876_FONT_ENCODING_8859_1 | ISO Latin 1 |