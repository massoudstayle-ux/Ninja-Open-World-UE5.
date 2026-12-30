# Unreal Engine 5.7 setup

## Target version
Unreal Engine **5.7**.

## Project descriptor
Open `NinjaOpenWorld.uproject` with Unreal Engine 5.7. The descriptor currently defines a Blueprint-first project and enables the built-in Enhanced Input plugin.

## First editor steps
1. Open the project in Unreal Engine 5.7.
2. Allow the editor to create any local project files it needs.
3. Create a level at `Content/Maps/Village_Main`.
4. Set up the player character only after checking the scale, skeleton, and animation compatibility of the supplied `player.glb` and animation archive.
5. Keep imported assets separate from original source files.

## Important limitation
The repository setup does not prove that the project opens or packages successfully. It must still be opened and checked in the Unreal Editor 5.7 environment. No Unreal build or visual test has been run as part of this repository setup.
