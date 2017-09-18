On each voxel, 4 values are stored:
* a float to determine whether the point is inside or outside
* 2 material indexes (between 0 and 255)
* an alpha (float between 0 and 1) to blend between those materials

So you can have on each voxel 2 different materials at a time.

## How to use voxel materials in my UE material?
Voxel material data is passed to UE materials using vertex colors.
To simplify selection 4 material selection nodes are in the content of the example project.
The best way to learn how to use them is to look at the VoxelMaterial folder, which contains example materials.

**Warning:** Shaders are very bad with branches (ifs), and can lag very quickly if you use too many selection channels

## UV Coordinates
As the terrain is dynamically generated, UV coordinates cannot be computed.
This is why triplanar projection is used.

To use it, replace your texture source with a SimpleTriplanarProjection node.
You can also use SimpleTriplanarProjectionWithTop if you want to change the texture based on the material orientation.

If you need texture offset (eg for water), use SimpleTriplanarProjectionWithOffset and SimpleTriplanarProjectionWithTopAndOffset