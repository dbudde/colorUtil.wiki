**colorUtil**is a ColdFusion based utility component for converting hexadecimal based colors to RGB based colors and vice versa. The component provides easy methods for retrieving a Java Color (java.awt.Color) object based on RGB or hexadecimal representations. Below you will find a list of available methods and descriptions of what they do.

## Methods

### argbToInteger(alpha, red, green, blue) - returns numeric
Takes ARGB value and converts it to a single integer RGBA represenation.

#### Arguments
* **alpha** - (numeric / required) Value representing the alpha level (opacity) of the color (0 - 255).
* **red** - (numeric / required) Value representing the red level of the color (0 - 255).
* **green** - (numeric / required) Value representing the green level of the color (0 - 255).
* **blue** - (numeric / required) Value representing the blue level of the color (0 - 255).

#### Usage
    argb = colorUtil.argbToInteger(255, 255, 0, 0);
    argb2 = colorUtil.argbToInteger(argumentCollection = colorUtil.hexToRGBA("FF0000"));
<br>
