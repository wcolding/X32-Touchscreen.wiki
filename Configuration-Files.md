# Cameras.ini
Camera entries require 4 total parameters:

`Header` - the name of the camera/mix in brackets

`MainColor` - the color to use behind the name and in the camera selection dropdown (as a hex code, with no `0x` or additional markings)

`BGColor` - the color of the background (as a hex code, with no `0x` or additional markings)

`Bus` - the X32 MixBus on which this camera control will operate

Example:
```
[A CAM]
MainColor = CC0000FF   // darker red for better contrast with white text
BGColor   = E06666FF   // lighter red for better contrast with buttons
Bus       = 1          // MixBus 1 on the X32
```