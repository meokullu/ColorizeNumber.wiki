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

```
#### Constructors
```
RandomColorLimit(byte redMax, byte greenMax, byte blueMax);
```
```
RandomColorLimit(byte redMin, byte redMax, byte greenMin, byte greenMax, byte blueMin, byte blueMax);
```