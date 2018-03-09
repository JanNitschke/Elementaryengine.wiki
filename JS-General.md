All setters return true if the operation succeeded or false if there was an error.

***

Its highly recommended to load all needed meshs in the beginning, since every time you add a mesh the engine needs to rebuild the world. 

***

The script `main.js` is loaded on startup. It should contain a function `OnTick()` wich will be called each frame.