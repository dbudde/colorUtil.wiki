**colorUtil**is a ColdFusion based utility component for converting hexadecimal based colors to RGB based colors and vice versa. The component provides easy methods for retrieving a Java Color (java.awt.Color) object based on RGB or hexadecimal representations. Below you will find a list of available methods and descriptions of what they do.

## Methods

### argbToInteger(alpha, red, green, blue) - returns numeric
Takes ARGB value and converts it to a single integer RGBA representation.

#### Arguments
* **alpha** - (numeric / required) Value representing the alpha level (opacity) of the color (0 - 255).
* **red** - (numeric / required) Value representing the red level of the color (0 - 255).
* **green** - (numeric / required) Value representing the green level of the color (0 - 255).
* **blue** - (numeric / required) Value representing the blue level of the color (0 - 255).

#### Usage
    argb = colorUtil.argbToInteger(255, 255, 0, 0);
    argb2 = colorUtil.argbToInteger(argumentCollection = colorUtil.hexToRGBA("FF0000"));
<br>


### getColor(hexColor) or getColor(red, green, blue) - returns java.awt.Color
Takes a hex color value or RGB and returns a Java color object. This method can be called multiple ways shown in the examples below.

#### Arguments
* **hexColor** - (string) Hex value representing a color.
* **alpha** - (numeric) Value representing the alpha level (opacity) of the color (0 - 255).
* **red** - (numeric) Value representing the red level of the color (0 - 255).
* **green** - (numeric) Value representing the green level of the color (0 - 255).
* **blue** - (numeric) Value representing the blue level of the color (0 - 255).

#### Usage
    color = colorUtil.getColor("FF0000");         // Hex
    color2 = colorUtil.getColor("FF0000", 100);   // Hex w/ Alpha
    color3 = colorUtil.getColor(255, 0, 0);       // RGB
    color4 = colorUtil.getColor(255, 0, 0, 100);  // RGBA
<br>


### hexToColor(hexColor, alpha) - returns java.awt.Color
Takes a hex based web color and returns a java Color object. Returns a 'black' color object if an invalid hex color is given. This method is called by the [getColor()](#getcolorhexcolor-or-getcolorred-green-blue---returns-javaawtcolor) method.

#### Arguments
* **hexColor** - (string) Hex value representing a color.
* **alpha** - (numeric) Value representing the alpha level (opacity) of the color (0 - 255).

#### Usage
    color = colorUtil.hexToColor("FF0000");         // Hex
    color2 = colorUtil.hexToColor("FF0000", 100);   // Hex w/ Alpha
<br>


### hexToRGB(hexColor) - returns struct
Converts a hex based color to a RGB representation.

#### Arguments
* **hexColor** - (string) Hex value representing a color.

#### Usage
    rgb = colorUtil.hexToRGB("FF0000");
<br>


### hexToRGBA(hexColor) - returns struct
Converts a hex based color to a RGBA representation.

#### Arguments
* **hexColor** - (string) Hex value representing a color.

#### Usage
    rgba = colorUtil.hexToRGBA("FF0000");
<br>