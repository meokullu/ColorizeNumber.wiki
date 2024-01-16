###  CreateFrameFromData
```
CreateFrameFromData(string numericText, int width, int height, Func<byte, RGBColor> colorizeFunction)
```
Returns Frame which consists array list of RGBColor.

* string numericText: Numerical string text. E.g "1071"

* int width: Width of frame. This value creates resoultion with height.

* int height: Height of frame. This value creates resoultion with width.

* Func<byte, RGBColor> colorizeFunction: A functions which will be used to choose colors for specified number.

### ColorizeFunc

All colorize functions return RGBColor.

* byte number: Number value which will be converted to RGBColor via function.

```
ColorizeFunc(byte number)
```
```
ColorizeFuncMidTones(byte number)
```
```
ColorizeFuncByDuality(byte number)
```
```
ColorizeFuncByRedRate(byte number)
```
```
ColorizeFuncByGreenRate(byte number)
```
```
ColorizeFuncByBlueRate(byte number)
```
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
