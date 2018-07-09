Represents a native asset. To be Rendered each asset needs to have a mesh attached via `mesh.attachTo(Asset)`.

# Constructor

### `new Asset(Vec3 position, Vec3 Scale, Number mass,[optional]Level level);`

# Member functions

### `Asset.setPosition(Vec3 val);`
set the position of the asset to val;

### `Asset.getPosition();`
returns the position of the asset;

### `Asset.setScale(Vec3 val);`
set the scale of the asset to val;

### `Asset.getScale();`
returns the scale of the asset;

### `Asset.setRotation(Vec3 val);`
set the rotation of the asset to val;

### `Asset.setRotation();`
returns the rotation of the asset;

### `Asset.setMass(number val);`
set the mass of the asset to val;

### `Asset.getMass();`
returns the mass of the asset;

### `Asset.setColliderOffset(Vec3 positionOffset, Vec3 sizeOffset);`
set the offset of the assets collider . The collider is a cube with size (1,1,1) (+/- 0.5 in each direction) centered at the position of the asset and scaled the same as the asset. If the center of your asset is not on (0,0,0) in your .obj file or its bigger/smaller then (1,1,1) you need to adjust the collider using this function.

### `Asset.setColliderOffsetPos();`
get the position offset of the assets collider as Vec3. 

### `Asset.setColliderOffsetSize();`
get the size offset of the assets collider as Vec3. 

### `Asset.destroy();`
destroy & delete the asset. 