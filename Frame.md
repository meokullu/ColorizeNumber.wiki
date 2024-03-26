### Frame
`Frame` is simple image data class. It has array of `RGBColor` named ColorList, `Width` and `Height`. It has two constructors.
```
Frame(int width, int height)
{
    ColorList = new RGBColor[width * height];
    Width = width;
    Height = height;
}
```
```
Frame(int width, int height, RGBColor[] colorList)
{
    ColorList = colorList;
    Width = width;
    Height = height;
}
```