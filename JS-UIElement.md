Represents a UI Element on the screen. Rendered after the scene. Size and Positions are calculated by : `ValueInPercent * ScreenSize + ValueInPx`. Use this to ensure your UI looks the same on different aspect ratios. 
# Constructor

`new UIElement(positionIn%,`
              `posistionInPX, `
              `sizeIn%, `
              `sizeInPx, `
              `foregroundColor, `
              `backgroundColor, `
              `opacity, `
              `backgroundBlurr, `
              `zindex, `
              `texture, `
              `alphamap);`

# Member Functions 

### `UIElement.setPositionPc(Vec3 positionInPercent);`
Set the position in percent - information on how this affects the element is at the top of this page. 

### `UIElement.setPositionPx(Vec3 positionInPixel)`;`
Set the position in pixel- information on how this affects the element is at the top of this page. 

### `UIElement.setSizePc(Vec3 sizeInPercent);`
Set the size in percent - information on how this affects the element is at the top of this page. 

### `UIElement.setSizePx(Vec3 sizeInPixel);`
Set the size in pixel- information on how this affects the element is at the top of this page. 

### `UIElement.setColorFg(Vec3 foregroundColor);`
Set the color of the foreground. foreground equals white on the alpha map. Grayscale in alphamap possible.

### `UIElement.setColorBg(Vec3 BackgroundColor);`
SUBJECT TO CHANGE. Set the color of the background. foreground equals black on the alpha map. usualy left to Vec3(0,0,0) for transperent background. Grayscale in alphamap possible. 
