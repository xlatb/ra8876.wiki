# Initialization

# Test

    void colorBarTest(bool enabled)

Enables or disables the colour bar test. When enabled, the RA8876 outputs a pattern of horizontal bars of various colours to the display. Note that these bars are generated on the fly. They are not written to video memory.

# Pixel drawing

    void drawPixel(int x, int y, uint16_t color)

Draws a dot at position (**x**, **y**) in the colour **color**.

# Shape drawing

    void drawLine(int x1, int y1, int x2, int y2, uint16_t color)

Draws a line from (**x1**, **y1**) to (**x2**, **y2**) in the colour **color**.

    void drawRect(int x1, int y1, int x2, int y2, uint16_t color)
    void fillRect(int x1, int y1, int x2, int y2, uint16_t color)

Draws the a rectangle with one corner at (**x1**, **y1**) and the opposite corner at (**x2**, **y2**) in the colour **color**. The **drawRect** method draws only the outline, but the **fillRect** method draws a filled rectangle.