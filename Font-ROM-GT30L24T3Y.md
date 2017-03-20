# Font ROM GT30L24T3Y

This chip is also known as ER3303-1.

The following table details the known fonts that the RA8876 can use from this chip.

Note that the "range" column just gives the minimum and maximum supported character. Not every character within the stated range will necessarily be available.

| Note | Family | Width | Height | Encoding | Range (hex) |
|---|---|---|---|---|---|
| | FIXED | 8 | 16 | ASCII | 20-7F |
|[1](#note-1) | FIXED | 15 | 16 | GB2312 | A1A1-F7FE |
| | | | | GB12345 | A140-F9A9 |
| | | | | BIG5 | A140-F9DC |
| | | | | UNICODE | 00A0-FF50 |
|[1](#note-1) | FIXED | 24 | 24 | GB2312 | A1A1-F7FE |
| | | | | GB12345 | A140-F9A9 |
| | | | | BIG5 | A140-F9DC |
| | | | | UNICODE | 00A0-FF50 |
| | ARIAL | varies | 16 | ASCII | 20-7F |
| | ARIAL | varies | 24 | ASCII | 20-7F |

## Notes

### Note 1

This is a Chinese font, and is not great for use with Latin text. There is a Unicode encoding, but it does not cover the ASCII range. It does include the [fullwidth forms](https://en.wikipedia.org/wiki/Halfwidth_and_fullwidth_forms) of the ASCII characters, which can be used as a workaround.


