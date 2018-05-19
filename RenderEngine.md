## To write a custom render engine you just need to implement 'ERenderer.h'.

ATM there are 3 render engine provided. 
All are using OpenGL, but it should be possible to use DirectX.

1. 'EModularRenderer' is the one recommended to use. It uses a modular layout, to make customization and expansion easy. Its a deferred rasterizer.
2. 'ERasterizer' is an earlyer version of 'EModularRenderer' wich is not modular and will be fully replaced. Only use it as a fallback layer if the modular version doesn't work for you yet.
3. 'ERaytracer' is a computeshader raytracer. Many features and acceleration structures are in the work, but wont be ready anytime soon. Its intended to become part of 'EModularRenderer' later to enable more effects.

Detailed documentation will be added in this Wiki once the main features are finished.