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

