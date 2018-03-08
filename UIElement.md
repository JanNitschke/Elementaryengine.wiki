Represents a UI Element on the screen. Rendered after the scene. Size and Positions are calculated by : `ValueInPercent * ScreenSize + ValueInPx`. Use this to ensure your UI looks the same on different aspect ratios. 
# Constructor

new UIElement(positionIn%,
              posistionInPX, 
              sizeIn%, 
              sizeInPx, 
              foregroundColor, 
              backgroundColor, 
              opacity, 
              backgroundBlurr, 
              zindex, 
              texture, 
              alphamap);

# Member Functions 

### UIElement.setPositionPc(Vec3 positionInPercent);

### UIElement.setPositionPx(Vec3 positionInPixel);

### UIElement.setSizePc(Vec3 sizeInPercent);

### UIElement.setSizePx(Vec3 sizeInPixel);

### UIElement.setColorFg(Vec3 foregroundColor);

### UIElement.setColorBg(Vec3 BackgroundColor);