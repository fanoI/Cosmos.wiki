# From the point of view of the users

The user of a Cosmos kernel should not know neither be interested on what driver is used to draw onto the screen, he simply should use a generic abstract system that only at low level (Ring 1 and Ring 0) interact with the hardware.
To be clear this class / classes should permit to draw points, lines and rectangles on screen it is not intention of this work to create a widget toolkit neither this probably should be part of the Cosmos kernel instead this class / classes should be seen as an array of basic blocks.

## The Colordepth enum
The possible color depth that a Mode could support: 4 bit (16 colors), 8 bit (256 colors), 16 bit (65535 colors) and 32 bit.

## The Mode structure
This represent a Video mode in the most generic and simply way as the number of line per rows and with a color dept.

### List of Methods of the Mode structure
1. Mode(int line, int rows, Colordepth colordepth): a simple constructor
2. ToString() convert a Mode in its string representation
3. Operator== it will be important for VBE3 to have the possibility to check if a Mode is equal to another
4. Operator!= required if "==" is implemented
5. GetHashCode() required for IEquatable interface

Why is this not simply an enum with the VESA predefined modes? Principally for two motivations:

1. The VESA modes are defined until 1280x1024 and then no more. VESA suggests for VBE3 to query the Graphic card of the list of available modes and then search if the requested mode is valid. This is surely true for proprietary drivers too.
2. Cosmos is tough to be portable and work on other architecture so use VESA modes would link us improperly to the PC architecture

## The Screen static class
This class represents an abstract screen in which the user could define the size (an other way to see the mode) and draw inside of it. This is done on "imitation" of the System.Draw.Graphic and will use some objects that are defined for that for example Point, Color and Rectangle sadly it is impossible to plug it totally as the 

### List of Properties of the Screen class
mode: get / set the mode of the video card to _mode_. It throws if the selected _mode_ is not supported by the video card

### List of Methods of the Screen class

1. List <Mode> getAviableModes() returns the list of modes that the video card supports
2. void DrawPoint(Color color, Point point) draws a point at the coordinates specified by _point_ with the specified _color_
3. void DrawPoint(Color color, PointF point) draws a point at the coordinates specified by _point_ (as float) with the specified _color_
4. void DrawLine(Color color, Point start, Point end) draws a line at the coordinates specified by _start_ and _end_ with the specified _color_
5. void DrawLine(Color color, PointF start, PointF end) draws a line at the coordinates specified by _start_ and _end_ with the specified _color_
6. void DrawRectangle(Color color, Point start, Int32 width, Int32 height) draws a rectangle specified by a coordinate pair, a width, and a height
7. void DrawRectangle(Color color, PointF start, Single width,Single height) draws a rectangle specified by a coordinate pair, a width, and a height
8. void DrawRectangle(Color color, Rectangle rectangle) draws a rectangle specified by a Rectangle structure
9. void DrawImage(Image, Point) draws the specified Image, using its original physical size, at the specified location
10. void DrawImage(Image, PointF) draws the specified Image, using its original physical size, at the specified location
11. void DrawString(String, Font, Brush, Point) draws the specified text string at the specified location with the specified Brush and Font objects. For now Brush will not have effect in the sense that the string will be always completely filled.
12. void DrawString(String, Font, Brush, PointF) draws the specified text string at the specified location with the specified Brush and Font objects. For now Brush will not have effect in the sense that the string will be always completely filled.

For now more "exotic" methods of the Graphic class will be not implemented (methods to draw polygons, to draw curves, elepisis...). I see as more critical to implement DrawImage and DrawString the first one depends from the Image class (an abstraction of a bitmap) while the other will depend from Font and Brush while the second could be a generic implementation as already said Font is a more high level concept that maybe is to the OS implementer to decide and not to be enforced by the kernel. Another possibility will be to left this out the Screen class in the end a String could be emulated creating an Image (a bitmap) in memory a drawing that...


