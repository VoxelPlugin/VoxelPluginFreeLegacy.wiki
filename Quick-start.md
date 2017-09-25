## Install the plugin
* Create a `Plugins` folder in your game directory
* Download latest Voxel.zip from [releases](https://github.com/Phyronnaz/MarchingCubes/releases) and extract it in the `Plugins` folder
* Make sure you have `MyProject/Plugins/Voxel/Voxel.uplugin` and not `MyProject/Plugins/Voxel/Voxel/Voxel.uplugin`
* If C++: add `"Voxel"` as public dependency in `MyProject.Build.cs`  
(should be `PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore", "Voxel" });`)
* Enable the plugin in the editor and restart

## Install the content
Content is required to use materials. To use it simply download the repo and
[migrate](https://docs.unrealengine.com/latest/INT/Engine/Content/Browser/UserGuide/Migrate/)
needed assets to your project (all you should need is the VoxelMaterial folder and eventually VoxelPlayerController)

## Quick start
Once you have installed the plugin, you can add a VoxelWorld actor to your scene.
To do so simply search for the "Voxel World" class in the Modes tab (on the left), and drag it into your scene.
You can then play, and the voxel world should appear.

Your character must have a `VoxelInvoker` component to have the right LODs.

## Plugin does not compile
* Install [Visual studio 2017](https://docs.unrealengine.com/latest/INT/Programming/Development/VisualStudioSetup/) (not working with 2015)
* Generate the project files (right click on the .uproject)
* Open generated .sln with Visual Studio and build
* If it does not work create an [issue](https://github.com/Phyronnaz/MarchingCubes/issues)
