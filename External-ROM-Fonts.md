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

List of font encodings:

| Family | Constant | Encoding |
|---|---|---|
| ASCII | RA8876_FONT_ENCODING_ASCII | ASCII |
| Unicode | RA8876_FONT_ENCODING_UNICODE | Unicode (UCS-2?) |
| ISO 8859 | RA8876_FONT_ENCODING_8859_1 | ISO 8859-1 (Latin 1) |
|| RA8876_FONT_ENCODING_8859_2 | ISO 8859-2 (Latin 2: Eastern European) |
|| RA8876_FONT_ENCODING_8859_3 | ISO 8859-3 (Latin 3: South European) |
|| RA8876_FONT_ENCODING_8859_4 | ISO 8859-4 (Latin 4: Northern European) |
|| RA8876_FONT_ENCODING_8859_5 | ISO 8859-5 (Latin/Cyrillic) |
|| RA8876_FONT_ENCODING_8859_7 | ISO 8859-7 (Latin/Greek) |
|| RA8876_FONT_ENCODING_8859_8 | ISO 8859-8 (Latin/Hebrew) |
|| RA8876_FONT_ENCODING_8859_9 | ISO 8859-9 (Latin 5: Turkish) |
|| RA8876_FONT_ENCODING_8859_10 | ISO 8859-10 (Latin 6: Nordic) |
|| RA8876_FONT_ENCODING_8859_11 | ISO 8859-11 (Latin/Thai) |
|| RA8876_FONT_ENCODING_8859_13 | ISO 8859-13 (Latin 7: Baltic Rim) |
|| RA8876_FONT_ENCODING_8859_14 | ISO 8859-14 (Latin 8: Celtic) |
|| RA8876_FONT_ENCODING_8859_15 | ISO 8859-15 (Latin 9: Western European) |
|| RA8876_FONT_ENCODING_8859_16 | ISO 8859-16 (Latin 10: South-Eastern European) |
|Chinese| RA8876_FONT_ENCODING_GB2312 | GB2312 (Simplified Chinese) |
|| RA8876_FONT_ENCODING_GB18030 | GB12345/GB18030 (Chinese) |
|| RA8876_FONT_ENCODING_BIG5 | Big5 (Traditional Chinese) |
|Japanese| RA8876_FONT_ENCODING_UNIJAPAN | "Uni-Japanese" |
|| RA8876_FONT_ENCODING_JIS0208 | JIS X 0208 |
|Other| RA8876_FONT_ENCODING_LGCATH | Latin/Green/Cyrillic/Arabic/Thai/Hebrew |

