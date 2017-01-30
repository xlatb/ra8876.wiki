# Internal fonts

## Fonts

The RA8876 has three internal fonts available:

| Constant | Width | Height |
|---|---|---|
| RA8876_FONT_SIZE_8X16 | 8 | 16 |
| RA8876_FONT_SIZE_12X24 | 12 | 24 |
| RA8876_FONT_SIZE_16X32 | 16 | 32 |

Use the selectInternalFont() method to select one. For example:

    tft.selectInternalFont(RA8876_FONT_SIZE_8X16);  // Select the 8x16 font

## Character Encodings

There are four 8-bit character encodings available:

| Encoding | Constant | Description |
|---|---|---|
| [ISO Latin 1](https://en.wikipedia.org/wiki/ISO/IEC_8859-1) | RA8876_FONT_ENCODING_8859_1 | Western Europe / America / Oceania |
| [ISO Latin 2](https://en.wikipedia.org/wiki/ISO/IEC_8859-2) | RA8876_FONT_ENCODING_8859_2 | Eastern Europe |
| [ISO Latin 4](https://en.wikipedia.org/wiki/ISO/IEC_8859-4) | RA8876_FONT_ENCODING_8859_4 | Northern European |
| [ISO Latin 5](https://en.wikipedia.org/wiki/ISO/IEC_8859-5) | RA8876_FONT_ENCODING_8859_5 | Cyrillic |

You can select an encoding by giving a second argument to selectInternalFont():

    tft.selectInternalFont(RA8876_FONT_SIZE_12X24, RA8876_FONT_ENCODING_8859_5);  // Select 12x24 font with Latin 5 (Cyrillic) encoding

If you're not sure which encoding you want, you probably want Latin 1, which is the default.



## Scaling

You can also scale your text by a factor of 1 to 4. If your scale factor is higher than 1, you will end up with doubled pixels and your font will look blocky. You can also control the scaling in the horizontal and vertical directions independently.

Use the setTextScale() method to control the scaling. For example:

    tft.setTextScale(4);  // 4x scaling
    tft.setTextScale(1, 2);  // Normal width, but doubled height

Not every scaling setting makes sense when using the internal font. For example, there is no point taking the 8x16 font and scaling it by 2, since taking the 16x32 font and scaling it by 1 would give you the same size of text without the blockiness.