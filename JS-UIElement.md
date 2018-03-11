Represents a UI Element on the screen. Rendered after the scene. Size and Positions are calculated by : `ValueInPercent * ScreenSize + ValueInPx`. Use this to ensure your UI looks the same on different aspect ratios. 
# Constructor

full  constructor:
### `new UIElement(positionIn%,
###                posistionInPX, 
###                sizeIn%, 
###                sizeInPx, 
###                foregroundColor, 
###                backgroundColor, 
###                opacity, 
###                backgroundBlurr, 
###                zindex, 
###                texture, 
###                alphamap);`   

Its also possible to construct an empty element with 
### `new UIElement()`
and set the parameters later using the member functions.

# Member Functions 

### `UIElement.setPositionPc(Vec3 positionInPercent);`
set the position in percent. - information on how this affects the element is at the top of this page. 

### `UIElement.getPositionPc();`
get the position in percent. Returns Vec3. - information on how this affects the element is at the top of this page. 

### `UIElement.setPositionPx(Vec3 positionInPixel);`
set the position in pixel. - information on how this affects the element is at the top of this page. 

### `UIElement.getPositionPx();`
get the position in pixel. Returns Vec3. - information on how this affects the element is at the top of this page. 

### `UIElement.setSizePc(Vec3 sizeInPercent);`
set the size in percent - information on how this affects the element is at the top of this page. 

### `UIElement.getSizePc();`
get the size in percent. Returns Vec3. - information on how this affects the element is at the top of this page. 

### `UIElement.setSizePx(Vec3 sizeInPixel);`
set the size in pixel- information on how this affects the element is at the top of this page. 

### `UIElement.getSizePx();`
get the size in pixel. Returns Vec3. - information on how this affects the element is at the top of this page. 

### `UIElement.setColorFG(Vec3 foregroundColor);`
set the color of the foreground. Foreground equals white on the alpha map. Grayscale in alphamap possible.

### `UIElement.getColorFG();`
get the color of the foreground. Foreground equals white on the alpha map. Grayscale in alphamap possible. Returns Vec3.

### `UIElement.setColorBG(Vec3 BackgroundColor);`
SUBJECT TO CHANGE. Set the color of the background. Background equals black on the alpha map. Usually left to Vec3(0,0,0) for transperent background. Grayscale in alphamap possible. 

### `UIElement.getColorBG();`
get the color of the Background. Foreground equals white on the alpha map.Background equals black on the alpha map. Usually left to Vec3(0,0,0) for transperent background. Grayscale in alphamap possible. 

### `UIElement.setBackgroundBlur(number val);`
set the backgroundblur to val. (frosted Glass effect) If val = 0 blur is completely disabled saving performance.

### `UIElement.setTexture(Texture val);`
set the Texture of the element to val.

### `UIElement.getTexture();`
get the Texture of the element. Returns a texture object.

### `UIElement.setAlphaMap(Texture val);`
set the alpha mapof the element to val.

### `UIElement.getAlphaMap();`
get the alpha map of the element. Returns a texture object.