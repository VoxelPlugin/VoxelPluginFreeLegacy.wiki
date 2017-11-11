To create a custom world generator, create a C++ subclass of VoxelWorldGenerator.

You then have 3 methods to implement:

## SetVoxelWorld(AVoxelWorld* VoxelWorld)
Optional. Allows to get a reference to the current voxel world, to get its scale for instance.

**Warning:** Calls to the generator are multithreaded, be sure to only do safe things with the reference. What I recommend is storing the needed value (eg scale) in a class variable.

## GetDefaultValue(int X, int Y, int Z)
Ints X, Y and Z are the current position. What you need to return is the density at position (X, Y, Z) (should be between -1 and 1).

**Warning:** Performance here is critical, as this function is called 4096 times per chunks, times 1000+ chunks.

**Warning:** Be sure to do only thread safe stuff, and don't do random thing: if GetDefaultValue change over time, game will crash

_Example:_ SphereWorldGenerator

```
float USphereWorldGenerator::GetDefaultValue(int X, int Y, int Z)
{
    // Distance to the center
    float Distance = FVector(X, Y, Z).Size();

    // Alpha = -1 inside the sphere, 1 outside and an interpolated value on intersection
    float Alpha = FMath::Clamp(Distance - LocalRadius, -2.f, 2.f) / 2;

    // Multiply by custom HardnessMultiplier
    Alpha *= HardnessMultiplier;

    return Alpha * (InverseOutsideInside ? -1 : 1);
}
```

## GetDefaultMaterial(int X, int Y, int Z)
What you need to return is the `FVoxelMaterial`at position (X, Y, Z).

_Example:_ FlatWorldGenerator
```
FColor UFlatWorldGenerator::GetDefaultColor(int X, int Y, int Z)
{
    for (auto Layer : TerrainLayers)
    {
	if (Layer.Start <= Z && Z < Layer.Start + Layer.Height)
	{
		// if we are in this layer
		return FVoxelMaterial(Layer.Material1, Layer.Material2, Layer.Alpha);
	}
    }
    return FVoxelMaterial(DefaultMaterial1, DefaultMaterial2, DefaultAlpha);
}
```