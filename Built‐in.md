### Frame
`Frame` is simple image data class. It has array of `RGBColor` named ColorList, `Width` and `Height`. It has two constructors.
```
public Frame(int width, int height)
{
    ColorList = new RGBColor[width * height];
    Width = width;
    Height = height;
}
```
```
public frame(int width, int height, RGBColor[] colorList)
{
    ColorList = colorList;
    Width = width;
    Height = height;
}
```

### RGBColor
`RGBColor` is simplified version of `Color`
```
 public RGBColor(byte red, byte green, byte blue)
 {
     this.Red = red;
     this.Green = green;
     this.Blue = blue;
 }
```

```
 public RGBColor(Color color)
 {
     this.Red = color.R;
     this.Green = color.G;
     this.Blue = color.B;
 }
```
