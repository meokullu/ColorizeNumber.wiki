###  CreateFrameFromData
```
CreateFrameFromData(string numericText, int width, int height, Func<byte, RGBColor> colorizeFunction)
```
Returns Frame which consists array list of `RGBColor`.

* string numericText: Numerical string text. E.g "1071"
* int width: Width of frame. This value creates resolution with height.
* int height: Height of frame. This value creates resolution with width.
* Func<byte, RGBColor> colorizeFunction: A functions which will be used to choose colors for specified number.

```
CreateFrameRandomly(int width, int height, RGBColor[] colorList)
```
Returns a `Frame` which consists randomly colors from specified array of `RGBColor`.

* RGBColor[] colorList: Array of `RGBColor`, which its color items will be used to randomly distributed for create a frame.
* int width: Width of frame. This value creates resolution with height.
* int height: Height of frame. This value creates resolution with width.

![2024-02-26-07-53-44-759](https://github.com/meokullu/ColorizeNumber/assets/4971757/fe66bb0b-6235-4d80-808e-66488f4999f6)

```
Frame CreateFrameRandomly(int width, int height, RandomColorLimit limits);
```

```
CreateFrameRandomly(int width, int height);
```
Returns a `Frame` which colors randomly distributed.

* int width: Width of frame. This value creates resolution with height.
* int height: Height of frame. This value creates resolution with width.

![2024-02-26-07-54-08-927](https://github.com/meokullu/ColorizeNumber/assets/4971757/c4d12b40-bdb0-4efa-ba01-cc182242dece)


### CreateBitmap

```
CreateBitmap(Frame frame)
```
Returns Bitmap which is filled with given colorList from frame.

* Frame frame: A frame which consists array list of RGBColor, width and height.

### GetBitmap

```
GetBitmap(Frame frame)
```
Returns Frame which is created with given frame.

* Bitmap bitmap: A bitmap.

### Color - RGBColor conversion.

```
ToColor(RGBColor rGBColor)
```
Returns Color.
* RGBColor rGBColor: RGBColor value whose will be converted to `System.Drawing.Color`.
```
ToRGBColor(Color color)
```
Returns RGBColor.
* Color color: Color value whose will be converted to `RGBColor`.
