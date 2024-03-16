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

### RGBColor
`RGBColor` is simplified version of `Color`
```
 RGBColor(byte red, byte green, byte blue)
 {
     this.Red = red;
     this.Green = green;
     this.Blue = blue;
 }
```

```
 RGBColor(Color color)
 {
     this.Red = color.R;
     this.Green = color.G;
     this.Blue = color.B;
 }
```

### RandomColorLimit
`RandomColorLimit` is a class to provide minimum and maximum red, green and blue values in byte.
```
RandomColorLimit
{
public byte RedMin;
public byte RedMax;
public byte GreenMin;
public byte GreenMax;
public byte BlueMin;
public byte BlueMax;
}
```
#### Constructors
```
RandomColorLimit(byte redMax, byte greenMax, byte blueMax);
```
```
RandomColorLimit(byte redMin, byte redMax, byte greenMin, byte greenMax, byte blueMin, byte blueMax);
```