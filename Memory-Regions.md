# Canvas region

The area of memory available to be written to is called the "canvas". It is defined by a linear start address and a width (or stride) per scan line:

    bool setCanvasRegion(uint32_t address, uint16_t width)

The address and width must both be a multiple of 4, and the maximum width is 8188. By default the canvas begins at address 0 and is the same width as the display.

Within the canvas region is a movable window which defines the actual area that drawing will take place within: 

    bool setCanvasWindow(uint16_t x, uint16_t y, uint16_t width, uint16_t height)

The data sheet calls this the "active window".

# Display region

Similar to the canvas region, there's a display region which controls the memory area that is available to be shown onscreen:

    bool setDisplayRegion(uint32_t address, uint16_t width)

Once again, the address and width must be a multiple of 4, and the maximum width is 8188. Usually, you will want the canvas region's width and the display region's width to match.

Within the display region, we can change the "display offset". This is the upper-left corner of the area that is shown onscreen, relative to the display region:

    bool setDisplayOffset(uint16_t x, uint16_t y)

You can scroll the screen by varying the x and y coordinates to display a different subsection of the entire display region.

The data sheet calls this the "main window".