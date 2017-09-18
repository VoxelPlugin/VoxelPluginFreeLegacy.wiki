World generators are spawned in the scene in AVoxelWorld::BeginPlay.

To create a custom world generator, create a C++ subclass of VoxelWorldGenerator.

You then have 3 methods to implement:

## SetVoxelWorld(AVoxelWorld* VoxelWorld)
Optional. Allows to get a reference to the current voxel world, to get its scale for instance.

**Warning:** Calls to the generator are multithreaded, be sure to only do safe things with the reference. What I recommend is storing the needed value (eg scale) in a class variable.

## GetDefaultValue(int X, int Y, int Z)
Ints X, Y and Z are obviously the current position. What you need to return is the value at position (X, Y, Z).

**Warning:** Performance here is critical, as this function is called 4096 times per chunks, times 1000+ chunks.

**Warning:** Be sure to do only thread safe stuff, and don't do random thing: if GetDefaultValue change over time, game will crash

_Example:_ SphereWorldGenerator

```
float ASphereWorldGenerator::GetDefaultValue(int X, int Y, int Z)
{
    // Distance to the center
    float Distance = FVector(X, Y, Z).Size();

    // Alpha = -1 inside the sphere, 1 outside and an interpolated value on intersection
    float Alpha = FMath::Clamp(Distance - LocalRadius, -2.f, 2.f) / 2;

    // Multiply by custom ValueMultiplier (allows for rocks harder to mine)
    Alpha *= ValueMultiplier;

    return Alpha * (InverseOutsideInside ? -1 : 1);
}
```

## GetDefaultColor(int X, int Y, int Z)
What you need to return is the FColor at position (X, Y, Z).
To do so use the `FVoxelMaterial` struct.

_Example:_ FlatWorldGenerator
```
FColor AFlatWorldGenerator::GetDefaultColor(int X, int Y, int Z)
{
    for (auto Layer : TerrainLayers)
    {
	if (Layer.Start <= Z && Z < Layer.Start + Layer.Height)
	{
		// if we are in this layer
		return FVoxelMaterial(Layer.Material1, Layer.Material2, Layer.Alpha).ToFColor();
	}
    }
    return FVoxelMaterial(DefaultMaterial1, DefaultMaterial2, DefaultAlpha).ToFColor();
}
```