The following is a list of all currently implemented SVGElement classes and their respective properties.

If you want to get more in depth information about how these elements and their parameters work, you can find them on [this site](https://www.w3schools.com/graphics/svg_reference.asp). All the SVGElements, if not explicitly stated are contained there

## Remarks

### Color Values

All color values are strings that can be in any format that is supported by CSS. This includes:

```css
"#7fffd4" /* Normal Hex */
"rgb(127, 255, 212)" /* RGB */
"#7fffd4a0" /* Hex with Alpha */
"rgba(127, 255, 212, 0.63)" /* RGB with Alpha */
"aquamarine" /* Named Color */
```

[More on supported color names](https://developer.mozilla.org/en-US/docs/Web/CSS/named-color)

### Recurring Properties

The following properties are implemented by all SVGElements:

-   `string CustomStyle`: A string containing CSS that will be applied to the element. This is applied after all other styles, so it can override them. This is useful if you want to apply styles that are not directly supported by the element.
-   **Mouse Events**: Every one of these events is in the format `Action<EventArgs> OnEventName`. The function must accept exactly one parameter, which must be of type `EventArgs`. Because they are all Mouse-Events, you can cast the `EventArgs` to `MouseEventArgs` to get more information. [More on that here](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.components.web.mouseeventargs?view=aspnetcore-8.0). All SVGElements have the following Mouse-Events:
    -   `Action<EventArgs> OnClick`: Fired when the element is clicked
    -   `Action<EventArgs> OnDoubleClick`: Fired when the element is double-clicked
    -   `Action<EventArgs> OnMouseEnter`: Fired when the mouse enters the element. For non-rectangular elements, this also works, so polygons won't fire this event when the mouse enters the bounding box, but when it enters the actual shape.
    -   `Action<EventArgs> OnMouseLeave`: Fired when the mouse leaves the element.
-   `string Cursor`: A string containing the cursor value of the element. Can be in any format that is supported by CSS. [List of supported cursor values](https://developer.mozilla.org/en-US/docs/Web/CSS/cursor)
-   `double Opacity`: A double between 0 and 1 that specifies the opacity of the element. 0 is completely transparent, 1 is completely opaque.
-   `List<object> Content`: A list of objects that are rendered inside the element. [More on that here](#content)`

### Coordinates

All coordinates are relative to the SVG viewBox. This box has the dimensions of `1620x1080`. It is possible to put coordinates outside of this box (for example for a cropped polygon) and negative coordinates are also possible (need to check that)

### Content

The `Content` property is a list of `object`. These objects are rendered inside the element, like the inner HTML of a div, like that:

```html
<div>
    <!-- This is the content -->
</div>
```

The content can be anything, but only specific types are rendered. Unsupported types are ignored. The following types are supported:

-   `string`: Inserted into the HTML as raw text
-   `MarkupString`: Inserted into the HTML as raw HTML. You can create a markup string like this: `new MarkupString("<div>Some HTML</div>")` or `(MarkupString)"<div>Some HTML</div>"`
-   `RenderFragment`: This is some advanced Blazor thing, it you can programmatically build Razor stuff. [More info here](https://learn.microsoft.com/en-us/aspnet/core/blazor/advanced-scenarios?view=aspnetcore-8.0)
-   `GameObject`: Every GameObject has the `GetRenderFragment` method, which returns a RenderFragment. Every SVGElement inherits from GameObject, so you can add any of those to the content.

## Shape Elements

All shape elements have the following properties:

-   `string Fill`: The fill color of the element
-   `double FillOpacity`: The opacity of the fill. 0 is completely transparent, 1 is completely opaque.
-   `string Stroke`: The color of the stroke
-   `double StrokeWidth`: The width of the stroke
-   `double StrokeOpacity`: The opacity of the stroke.

### Polygon

A polygon. The points are specified as a list of int[2] arrays objects.
[W3Schools](https://www.w3schools.com/graphics/svg_polygon.asp), [MDN](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/polygon)

#### Properties

-   `List<int[]>s Points`: The points of the polygon. Each point is an array of two integers, the x and y coordinate of the point. _Note: This type allows you to add more than 3 values into one point, but this will break something, so don't do it_

### Polyline

A polyline. The points are specified as a list of int[2] arrays objects. The difference to a polygon is that a polyline is not closed.
[W3Schools](https://www.w3schools.com/graphics/svg_polyline.asp), [MDN](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/polyline)

#### Properties

-   `List<int[]>s Points`: The points of the polyline. Each point is an array of two integers, the x and y coordinate of the point. _Note: This type allows you to add more than 3 values into one point, but this will break something, so don't do it_

### Rectangle

A rectangle. The coordinates are the top-left corner and the width and height. Important to note, that rectangles made with [imagemap.org](https://imagemap.org) don't give you the correct coords for the `Rectangle` class, but the coords of the top-left and bottom-right corners. Just write a little python script to convert them or something like that, it's not a big deal.
[W3Schools](https://www.w3schools.com/graphics/svg_rect.asp), [MDN](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/rect)

#### Properties

-   `int X`: The x-coordinate of the top-left corner of the rectangle
-   `int Y`: The y-coordinate of the top-left corner of the rectangle
-   `int Width`: The width of the rectangle
-   `int Height`: The height of the rectangle

### Circle

A circle. The coordinates are the center and the radius.
[W3Schools](https://www.w3schools.com/graphics/svg_circle.asp), [MDN](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/circle)

#### Properties

-   `int CX`: The x-coordinate of the center of the circle
-   `int CY`: The y-coordinate of the center of the circle
-   `int R`: The radius of the circle
-   `int PathLength`: The length of the path that the circle represents.

### Ellipse

An ellipse. The coordinates are the center and the radii.

#### Properties

-   `int CX`: The x-coordinate of the center of the ellipse
-   `int CY`: The y-coordinate of the center of the ellipse
-   `int RX`: The radius of the ellipse in x-direction
-   `int RY`: The radius of the ellipse in y-direction
-   `int PathLength`: The length of the path that the ellipse represents.

### Line

A straight line. The coordinates are the start and end points.
[W3Schools](https://www.w3schools.com/graphics/svg_line.asp), [MDN](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/line)

#### Properties

-   `int X1`: The x-coordinate of the start point
-   `int Y1`: The y-coordinate of the start point
-   `int X2`: The x-coordinate of the end point
-   `int Y2`: The y-coordinate of the end point
-   `int PathLength`: The length of the path that the line represents.

## Other Elements

### Text

Displays text. Can be used in two different ways.
[W3Schools](https://www.w3schools.com/graphics/svg_text.asp), [MDN](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/text)

#### Properties

-   `string InnerText`: The actual text
-   `bool ContentMode`: If set to `true`, the `InnerText` property is ignored and the `Content` property is used instead. If set to `false`, the `InnerText` property is used. Defaults to `false`

-   `int X`: The x-coordinate of the text
-   `int Y`: The y-coordinate of the text
-   `int DX`: The x-offset of the text
-   `int DY`: The y-offset of the text
-   `int Rotate`: The rotation of the text in degrees
    `int TextLength`: The length of the text. More like the width of the text. This is useful if you want to stretch the text to a specific width.
-   `string Fill`: The fill color of the text
-   `bool StretchLetters`: If set to `true`, the letters will be stretched to fit into the value specified in `TextLength`. If set to `false`, the letters will be spaced out to fit into the value specified in `TextLength`. Defaults to `false`
-   `int FontSize`: The size of the font in pixels
-   `string FontFamily`: The font family of the text. Can be in any format that is supported by CSS. [List of supported font families](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family)
-   `bool UserSelect`: If set to `true`, the text can be selected by the user. If set to `false`, the text cannot be selected. Defaults to `false`

### Tspan

Basically the same as a Text-Element, but it can't be used on its own. It has to be in the Content of a Text-Element. It has the same properties as the Text-Element. More on the usefulness of using Tspan instead of Text:
[W3Schools](https://www.w3schools.com/graphics/svg_text.asp), [MDN](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/tspan)

### Image

Displays an image. The coordinates are the top-left corner and the width and height. The image is displayed in the original aspect ratio, so the width and height are the maximum values.
[W3Schools](https://www.w3schools.com/graphics/svg_image.asp), [MDN](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/image)

#### Properties

-   `string ImagePath`: The URL of the image
-   `int X`: The x-coordinate of the top-left corner of the image
-   `int Y`: The y-coordinate of the top-left corner of the image
-   `int Width`: The width of the image
-   `int Height`: The height of the image

### RawMarkup

This is just a string, which gets converted to a MarkupString, and then rendered. So with this, you can insert raw HTML into the SVG. This is useful if you want to use SVG features that are not supported by the library.

#### Properties

-   `string Markup`: The raw HTML that should be rendered

### CustomObject

This is a way to use any SVG element there exists. You can use this to create elements that are not implemented by the Framework. This is useful if you want to use SVG features that are not supported by the library.

#### Properties

-   `string CustomTagName`: The tag of the element. This is the name of the element, like `rect`, `circle`, `polygon`, etc.
-   `Dictionary<string, object> Attributes`: A dictionary containing the attributes of the element. The key is the name of the attribute, the value is the value of the attribute.
-   `Dictionary<string, object> Styles`: A dictionary containing the styles of the element. The key is the name of the style, the value is the value of the style.
-   `Dictionary<string, Action<EventArgs>> Callbacks`: A dictionary containing the callbacks of the element. The key is the name of the callback, the value is the callback itself.

### ForeignObject

If you want to use normal HTML elements inside an SVG, you can use this. Takes a `CustomObject` as a child, which is the HTML element that should be rendered.
[W3Schools](https://www.w3schools.com/graphics/svg_foreignobject.asp), [MDN](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/foreignObject)

#### Properties

-   `int X`: The x-coordinate of the top-left corner of the foreign object
-   `int Y`: The y-coordinate of the top-left corner of the foreign object
-   `int Width`: The width of the foreign object
-   `int Height`: The height of the foreign object
-   `CustomObject Content`: The HTML element that should be rendered
