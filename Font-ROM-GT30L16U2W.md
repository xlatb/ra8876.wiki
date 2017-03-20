# Font ROM GT30L16U2W

This chip is also known as ER3301-1.

The following table details the fonts that the RA8876 can use from this chip.

Note that the "range" column just gives the minimum and maximum supported character. Not every character within the stated range will necessarily be available.

| Note | Family | Width | Height | Encoding | Range (hex) |
|---|---|---|---|---|---|
| | FIXED | 8 | 16 | ASCII | 20-7F |
| | FIXED | 15 | 16 | UNICODE | ? |
| Latin | FIXED | 8 | 16 | UNICODE | 00A0-0217 |
| Greek | FIXED | 8 | 16 | UNICODE | 0370-03CF |
| Cyrillic | FIXED | 8 | 16 | UNICODE | 0400-04F9 |
| | ARIAL | varies | 16 | ASCII | 20-7F |
| Latin | ARIAL | varies | 16 | UNICODE | 00A0-0217 |
| Greek | ARIAL | varies | 16 | UNICODE | 0370-03CF |
| Cyrillic | ARIAL | varies | 16 | UNICODE | 0400-04F9 |
| Arabian | ARIAL | varies | 16 | UNICODE | 0600-06F9 |
| Arabian [1](#note-1) | ARIAL | varies | 16 | ? | B000-B1F1 |
| | TIMES | varies | 16 | ASCII | 20-7F |
| Symbol [2](#note-2) | ? | 8 | 16 | GB2312 | ACA1-ACDF |

## Notes

### Note 1

Called "Arabian extendable", custom character set.

### Note 2

Although the encoding is GB2312, this looks like a custom character set of 64 symbols. The first 32 characters here match the first 32 of the [IBM BIOS character set](https://en.wikipedia.org/wiki/Code_page_437). The next 16 are icons for mobile devices (signal strength, battery, volume). The last 16 are math and currency symbols.

