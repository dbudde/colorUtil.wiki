**colorUtil**is a ColdFusion based utility component for converting hexadecimal based colors to RGB based colors and vice versa. The component provides easy methods for retrieving a Java Color (java.awt.Color) object based on RGB or hexadecimal representations. Below you will find a list of available methods and descriptions of what they do.

Please keep in mind that **colorUtil** extends [hexUtil](https://github.com/dbudde/hexUtil/wiki#methods) and inherits it's [methods](https://github.com/dbudde/hexUtil/wiki#methods). Click on the links to see the list of methods inherited from [hexUtil](https://github.com/dbudde/hexUtil/wiki#methods).

## Methods

### argbToInteger(alpha, red, green, blue) - returns numeric
Takes ARGB value and converts it to a single integer RGBA representation.

#### Arguments
* **alpha** - (numeric / required) Value representing the alpha level (opacity) of the color (0 - 255).
* **red** - (numeric / required) Value representing the red level of the color (0 - 255).
* **green** - (numeric / required) Value representing the green level of the color (0 - 255).
* **blue** - (numeric / required) Value representing the blue level of the color (0 - 255).

#### Usage
    rgbaInt = colorUtil.argbToInteger(255, 255, 0, 0);
    rgbaInt2 = colorUtil.argbToInteger(argumentCollection = colorUtil.hexToRGBA("FF0000"));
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


### isHexColor(hexValue) - returns boolean
Determines if a string is a web Hex value for a color.

#### Arguments
* **hexValue** - (string) A value to test to see if it is a hex based color.

#### Usage
    hexColor = "FF0000";
    
    if (colorUtil.isHexColor(hexColor))
    {
        color = colorUtil.getColor(hexColor);
    }
<br>


### rgbaToInteger(red, green, blue, alpha) - returns numeric
Takes RGBA value and converts it to a single integer RGBA representation.

#### Arguments
* **red** - (numeric / required) Value representing the red level of the color (0 - 255).
* **green** - (numeric / required) Value representing the green level of the color (0 - 255).
* **blue** - (numeric / required) Value representing the blue level of the color (0 - 255).
* **alpha** - (numeric / required) Value representing the alpha level (opacity) of the color (0 - 255).

#### Usage
    rgbaInt = colorUtil.argbToInteger(255, 0, 0, 255);
    rgbaInt2 = colorUtil.argbToInteger(argumentCollection = colorUtil.hexToRGBA("FF0000"));
<br>


### rgbToColor(red, green, blue, alpha) - returns numeric
Converts RGB or RGBA to a Java color object.

#### Arguments
* **red** - (numeric / required) Value representing the red level of the color (0 - 255).
* **green** - (numeric / required) Value representing the green level of the color (0 - 255).
* **blue** - (numeric / required) Value representing the blue level of the color (0 - 255).
* **alpha** - (numeric / required) Value representing the alpha level (opacity) of the color (0 - 255).

#### Usage
    color = colorUtil.rgbToColor(255, 0, 0);
    color2 = colorUtil.rgbToColor(255, 0, 0, 100);
<br>


### rgbToHex(red, green, blue) - returns struct
Converts RGB values to a hex color value.

#### Arguments
* **red** - (numeric / required) Value representing the red level of the color (0 - 255).
* **green** - (numeric / required) Value representing the green level of the color (0 - 255).
* **blue** - (numeric / required) Value representing the blue level of the color (0 - 255).

#### Usage
    hexColor = colorUtil.rgbToHex(255, 0, 0);
<br>

## [hexUtil Methods](https://github.com/dbudde/hexUtil/wiki#methods)