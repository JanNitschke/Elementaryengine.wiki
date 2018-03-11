Represents a Texture in the games texture array. 
### ALL TEXTURES NEED TO BE THE SAME DIMENSIONS!
More information on textures in this engine can be found in the general information part of this wiki.

# Constructor
### `new Texture(string path)`
loads a texture from path to the texture array and references to it.

### `new Texture(boolean b)`
creates a reference to the empty (plane white) texture on the texture array the value of b it doesn't matter, only the type, but its recommended to use `false` for compatibility with later versions