# Internal fonts

## Fonts

The RA8876 has an internal fixed-width serif font available in three sizes:

| Size constant | Width | Height |
|---|---|---|
| RA8876_FONT_SIZE_16 | 8 | 16 |
| RA8876_FONT_SIZE_24 | 12 | 24 |
| RA8876_FONT_SIZE_32 | 16 | 32 |

Use the selectInternalFont() method to select one. For example:

    tft.selectInternalFont(RA8876_FONT_SIZE_16);  // Select the 8x16 font

## Character Encodings

There are four 8-bit character encodings available:

| Encoding | Constant | Description |
|---|---|---|
| [ISO Latin 1](https://en.wikipedia.org/wiki/ISO/IEC_8859-1) | RA8876_FONT_ENCODING_8859_1 | Western Europe / America / Oceania |
| [ISO Latin 2](https://en.wikipedia.org/wiki/ISO/IEC_8859-2) | RA8876_FONT_ENCODING_8859_2 | Eastern Europe |
| [ISO Latin 4](https://en.wikipedia.org/wiki/ISO/IEC_8859-4) | RA8876_FONT_ENCODING_8859_4 | Northern European |
| [ISO Latin 5](https://en.wikipedia.org/wiki/ISO/IEC_8859-5) | RA8876_FONT_ENCODING_8859_5 | Cyrillic |

You can select an encoding by giving a second argument to selectInternalFont():

    tft.selectInternalFont(RA8876_FONT_SIZE_24, RA8876_FONT_ENCODING_8859_5);  // Select 12x24 font with Latin 5 (Cyrillic) encoding

If you're not sure which encoding you want, you probably want Latin 1, which is the default.

The ISO Latin encodings do not define any glyphs for the control chracters in the range 0-31 (0x0-0x1f), so instead they have made the first 32 symbols from the [IBM BIOS character set](https://en.wikipedia.org/wiki/Code_page_437) available in those locations. Note that the `print` and `println` methods will interpret some of these characters, like CR/LF, as control characters. If you really want to display them, you can use the `putChar` or `putChars` methods.

Also, the ISO Latin 1 encoding makes the extra characters from [Windows code page 1252](https://en.wikipedia.org/wiki/Windows-1252) available in the normally-empty 128-159 (0x80-0x9f) range.

## Scaling

You can also scale your text by a factor of 1 to 4. If your scale factor is higher than 1, you will end up with doubled pixels and your font will look blocky. You can also control the scaling in the horizontal and vertical directions independently.

Use the setTextScale() method to control the scaling. For example:

    tft.setTextScale(4);  // 4x scaling
    tft.setTextScale(1, 2);  // Normal width, but doubled height

Not every scaling setting makes sense when using the internal font. For example, there is no point taking the 8x16 font and scaling it by 2, since taking the 16x32 font and scaling it by 1 would give you the same size of text without the blockiness.