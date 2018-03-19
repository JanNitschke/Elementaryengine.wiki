Represents a native 3-dimensional vector. All Positions need to be passed as Vec3. May also be used for rotations or colors in wich case X = R, Y = G, Z = B.

# Constructor

### `new Vec3(number x, number y, number z);`

# Member functions

### getX();
returns the x component of the vector;

### getY();
returns the y component of the vector;

### getZ();
returns the z component of the vector;

### setX(number val);
set the x component of the vector to val;

### setY(number val);
set the y component of the vector to val;

### setZ(number val);
set the z component of the vector to val;

### scale(number val);
scales the vector by val;

### add(Vec3 val);
add val to the Vector;

### normalize(number val);
normalize the vector to length val;
