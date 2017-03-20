This chip is also known as ER3302-1.

The following table details the known fonts that the RA8876 can use from this chip.

Note that the "range" column just gives the minimum and maximum supported character. Not every character within the stated range will necessarily be available.

| Note | Family | Width | Height | Encoding | Range (hex) |
|---|---|---|---|---|---|
| | FIXED | 12 | 24 | ASCII | 20-7F |
|[1](Note-1)| FIXED | 24 | 24 | GB18030 | ? |
|[2](Note-2)| FIXED | 12 | 24 | GB2312 | AAA1~ABC0 |
| | ARIAL | varies | 24 | ASCII | 20-7F |
| | TIMES | varies | 24 | ASCII | 20-7F |

## Notes

### Note 1

Contains full-width Latin with repertoire similar to ASCII at A300-A3FF.

### Note 2

Called "extension font", with 126 characters. Encoding specified as GB2312, but seems to be a non-standard encoding covering Latin.