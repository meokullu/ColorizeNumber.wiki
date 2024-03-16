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

### ColorizeFunc

All colorize functions return RGBColor.

* byte number: Number value which will be converted to RGBColor via function.

```
ColorizeFunc(byte number)
```
![ColorizeFunc](https://github.com/meokullu/ColorizeNumber/assets/4971757/aa273b6f-67a0-4aa5-ba4e-39647c0eb2f7)

```
ColorizeFuncMidTones(byte number)
```
![ColorizeFuncMidTones](https://github.com/meokullu/ColorizeNumber/assets/4971757/68250718-a70e-4a91-b30b-7c5522ca0a46)

```
ColorizeFuncByRate(byte number)
```
![ColorizeFuncByRedRate](https://github.com/meokullu/ColorizeNumber/assets/4971757/ae738505-4442-4e2f-95f8-ae25e527a096)

```
ColorizeFuncByDuality(byte number)
```
![ColorizeFuncByDuality](https://github.com/meokullu/ColorizeNumber/assets/4971757/486fb06d-9ba2-42a0-930b-08679e5f8058)

```
ColorizeFuncByRedRate(byte number)
```
![ColorizeFuncByRedRate](https://github.com/meokullu/ColorizeNumber/assets/4971757/0998e37d-c11d-4b25-a680-069e56f7e03e)

```
ColorizeFuncByGreenRate(byte number)
```
![ColorizeFuncByGreenRate](https://github.com/meokullu/ColorizeNumber/assets/4971757/8363f02d-f341-4373-86d7-f1f42a9cf2e8)

```
ColorizeFuncByBlueRate(byte number)
```
![ColorizeFuncByBlueRate](https://github.com/meokullu/ColorizeNumber/assets/4971757/4d623f36-9133-4b36-9860-4684def35574)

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
