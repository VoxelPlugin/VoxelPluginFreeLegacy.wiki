## Install the plugin
**Requires UE 4.17 or 4.18**  
**Requires a C++ Project. If you have a blueprint one, please add a C++ class before this**
* Create a `Plugins` folder in your game directory
* 4.17: Download [https://github.com/Phyronnaz/Voxel](https://github.com/Phyronnaz/Voxel) and extract it in the `Plugins` folder
* 4.18: Download [https://github.com/Phyronnaz/Voxel/tree/4.18](https://github.com/Phyronnaz/Voxel/tree/4.18) and extract it in the `Plugins` folder
* You should have `MyProject/Plugins/Voxel/Voxel.uplugin` (or `MyProject/Plugins/Voxel-master/Voxel.uplugin`)
* Regenerate the project files (right click on .uproject)
* A .sln should have been created. If not, check your Visual Studio install
* Open the .sln and build from Visual Studio
* If C++: add `"Voxel"` as public dependency in `MyProject.Build.cs`  
(should be `PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore", "Voxel" });`)

## [Install Tutorial](https://www.youtube.com/watch?v=P17dQtaHxX0)

## Quick start
Once you have installed the plugin, you can add a VoxelWorld actor to your scene.
To do so simply search for the "Voxel World" class in the Modes tab (on the left), and drag it into your scene.
You can then play, and the voxel world should appear.
To add a material: check "Show plugin content" in the Content browser, and set the material of the VoxelWorld to `M_Colors_VoxelMaterial`

**Your character must have a `VoxelInvoker` component to have the right LODs.**

## Plugin does not compile or Unreal does not create .sln
* Install [Visual studio 2017](https://docs.unrealengine.com/latest/INT/Programming/Development/VisualStudioSetup/) (may not work with 2015). Make sure you have everything (Windows 8.1 SDK ...).
* If it does not work create an [issue](https://github.com/Phyronnaz/MarchingCubes/issues)

## Error C4800
You can either fix all the errors manually (`Variable` -> `(Variable != 0)`), or remove VS 2015 and install VS 2017.

## Example project
Download this repo and add to it the Open World Demo Collection.
