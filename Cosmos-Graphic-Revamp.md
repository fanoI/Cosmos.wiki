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

### List of Methods of the Screen class

1. List <Mode> getAviableModes() returns the list of modes that the video card supports
2. void setMode(Mode mode) set the mode of the video card to _mode_. It throws if the selected _mode_ is not supported by the video card
3. Mode getMode() get the current mode of the video card
4. void DrawPoint(Color color, Point point) draws a point at the coordinates specified by _point_
5. void DrawPoint(Color color, PointF point) draws a point at the coordinates specified by _point_ (as float)
6. void DrawLine(Color color, Point start, Point end) 
