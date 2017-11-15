## Install the plugin
**Requires UE 4.17 or 4.18**  
* Create a `Plugins` folder in your game directory
* Download the latest [Release](https://github.com/Phyronnaz/Voxel/releases) for your UE version and extract it in the `Plugins` folder
* You should have `MyProject/Plugins/Voxel/Voxel.uplugin`
* If C++: add `"Voxel"` as public dependency in `MyProject.Build.cs`  
(should be `PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore", "Voxel" });`)

## [Install Tutorial](https://www.youtube.com/watch?v=P17dQtaHxX0) (old)

## Quick start
Once you have installed the plugin, you can add a VoxelWorld actor to your scene.
To do so simply search for the "Voxel World" class in the Modes tab (on the left), and drag it into your scene.
You can then play, and the voxel world should appear.
To add a material: check "Show plugin content" in the Content browser, and set the material of the VoxelWorld to `M_Colors_VoxelMaterial`

**Your character must have a `VoxelInvoker` component to have the right LODs.**

## Example project
[With Open World Demo Collection Assets (7.6 GB)](https://drive.google.com/open?id=1SJ5kVcH2lPlaB3QuXo32xIvgd-bm3Vwo)

[Without (900 MB)](https://drive.google.com/open?id=1mvw8ubo0baxTSuaek8zZoujcW2F3oIus)

## Plugin does not compile or Unreal does not create .sln
* Install [Visual studio 2017](https://docs.unrealengine.com/latest/INT/Programming/Development/VisualStudioSetup/) (may not work with 2015). Make sure you have everything (Windows 8.1 SDK ...).
* If it does not work create an [issue](https://github.com/Phyronnaz/MarchingCubes/issues)

## Error C4800
You can either fix all the errors manually (`Variable` -> `(Variable != 0)`), or remove VS 2015 and install VS 2017.
