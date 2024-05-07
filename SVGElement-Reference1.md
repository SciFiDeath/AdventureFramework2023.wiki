## List of SVGElement classes

The following is a list of all currently implemented SVGElement classes and their respective properties.

If you want to get more in depth information about how these elements and their parameters work, you can find them on [this site](https://www.w3schools.com/graphics/svg_reference.asp). All the SVGElements, if not explicitly stated are contained there

### Remarks

#### Recurring Properties

-   `string Fill`: A string containing the color value of the element. Can be in any format that is supported by CSS.<br>
    E.g. `"#7fffd4"`, `"rgb(127, 255, 212)"`, `"#7fffd4a0"`, `"rgba(127, 255, 212, 0.63)"`, `"aquamarine"` ([List of supported color names](https://developer.mozilla.org/en-US/docs/Web/CSS/named-color))

-   `Action<EventArgs> OnClick`: A function that takes one parameter of type `EventArgs` and returns nothing. In the `OnClick` function, you can cast the `EventArgs` to `MouseEventArgs` to get more information. [More on that here](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.components.web.mouseeventargs?view=aspnetcore-8.0)

#### Coordinates

All coordinates are relative to the SVG viewBox. This box has the dimensions of `1080x1920`. It is possible to put coordinates outside of this box (for example for a cropped polygon) and negative coordinates are also possible (need to check that)

### Rectangle

Exactly what it sounds like. Important to note, that rectangles made with [imagemap.org](https://imagemap.org) don't give you the correct coords for the `Rectangle` class, but the coords of the top-left and bottom-right corners. Just write a little python script to convert them or something like that, it's not a big deal.

[More Info](https://www.w3schools.com/graphics/svg_rect.asp)

#### Properties

-   `int X`: The x-coordinate of the top-left corniner of the rectangle
-   `int Y`: The y-coordinate of the top-left corniner of the rectangle
-   `int Width`: The width of the rectangle
-   `int Height`: The height of the rectangle
-   `string Fill`
-   `Action<EventArgs> OnClick`

### Text

Displays text. Need to test more to be sure of what it all can do.

[More Info](https://www.w3schools.com/graphics/svg_text.asp)

#### Properties

**Will maybe be subject to minor changes in the near future**

-   `int X`
-   `int Y`
-   `string InnerText`: The actual text
-   `string Fill`
-   `string FontSize`
-   `FontFamily`: [More Info](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family)

### Image

An Image. What did you expect?

[More Info](https://www.w3schools.com/graphics/svg_image.asp)

#### Properties

-   `int X`: top-left corner X
-   `int Y`: top-left corner Y
-   `int Width`: Only specify either `Width` or `Height`. The image will not stretch if you specify both, but it can lead to some weird behaviour.
-   `int Height`
-   `string ImagePath`: The path to the image file, relative to the `wwwroot`-folder
-   `Action<EvenArgs> OnClick`

### Planned Elements

The following elements aren't yet implemented but it is planned to add them soon

-   `<line>/<polyline>`
-   `<polygon>`
-   `transform`-attribute
-   `<tspan>` More of an addition to `Text` than a standalone element
