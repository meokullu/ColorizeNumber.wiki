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
![ColorizeFunc](https://github.com/meokullu/ColorizeNumber/assets/4971757/661dd8f2-b71b-4f5a-80c7-0bb34f0a8cfe)

```
ColorizeFuncMidTones(byte number)
```
![ColorizeFuncMidTones](https://github.com/meokullu/ColorizeNumber/assets/4971757/c240a336-42ba-4ec1-a28a-2aca75a01fd5)

```
ColorizeFuncByDuality(byte number)
```
![ColorizeFuncByDuality](https://github.com/meokullu/ColorizeNumber/assets/4971757/2bba5f4e-4007-4932-95f8-c26fc05d6143)

```
ColorizeFuncByRedRate(byte number)
```
![ColorizeFuncByRedRate](https://github.com/meokullu/ColorizeNumber/assets/4971757/68b6d073-b81a-4140-8d89-639bc00b7cac)

```
ColorizeFuncByGreenRate(byte number)
```
![ColorizeFuncByGreenRate](https://github.com/meokullu/ColorizeNumber/assets/4971757/eb15bb1e-c977-4ca4-aa5c-ac1530dadb8e)

```
ColorizeFuncByBlueRate(byte number)
```
![ColorizeFuncByBlueRate](https://github.com/meokullu/ColorizeNumber/assets/4971757/0a872608-d3d9-488d-9ee8-eb5b24b209be)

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
