input is a static class. Its static members provide information on the user input.

# Member functions

### `input.getScroll();`
Get the scroll input from the player (returns a Vec3 with values in x and y -1 for down, 0 for none, 1 for up, z always 0)
Y is the vertical (normal) scroll - x the horizontal.

### `input.getKey(number keyID);`
Get the state of the key with the id keyID. Mappings can be foud at http://www.glfw.org/docs/latest/group__keys.html. returns true if the key is pressed, false if not.