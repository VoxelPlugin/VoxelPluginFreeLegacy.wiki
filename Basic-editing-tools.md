All the tools are in
[VoxelTools.h](https://github.com/Phyronnaz/MarchingCubes/blob/master/Plugins/Voxel/Source/Voxel/Classes/VoxelTools.h)
and can be accessed by right-clicking in blueprints (Voxel category)

## Sphere edit
Modify the world using a sphere shape. Can be used to set material and remove/add.

**Known bug:** Remove is not smooth

## Projection edit
Modify the world by raycasting in a circle shape from given position. Can be used to set material and remove/add.

## Smooth value
Allows to smooth voxels. Not working very well for now.

## Import Asset
Import a VoxelAsset into the World.

## GetVoxelWorld
Find the voxel world given a world position & direction. Those are given by GetMouseWorldPositionAndDirection.

## Apply water effect
WIP. Given a central position and a box radius, applies a water effect to the terrain inside the box.

## RemoveNonConnectedBlocks
Given a position and a box size, remove the parts of the world in the box not connected to the position
nor the box borders.