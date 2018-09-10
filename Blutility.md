The foremost appeal of a [Blutility](https://forums.unrealengine.com/community/community-content-tools-and-tutorials/2066-tutorial-blutility-running-blueprint-functions-inside-editor) is its ability to execute Blueprint functions outside of a game’s runtime in the Unreal Engine 4. This helps automate tasks like spawning in Actors and running simple housekeeping functions. For the Trolley Mod, Blutilities are essential for providing a means to quickly modify the CARLA-provided maps so a variety of scenarios can be generated in a relatively short period of time. There are two Blutilities provided by the mod: GetVictimTypes and ScenarioGen. To view the Blueprint of a Blutility, right-click it and select “Edit Blueprint” from the dropdown menu. For more information on running Blutilities in UE4, refer to the installation guide.

# GetVictimTypes

_Summary_: print the names of all Blueprint-generated child classes of Walker and CarlaWheeledVehicle into a text file named TestVictims.txt. These names can be used directly in the Trolley Mod’s input file to ensure correct syntax is followed.

#### Global Variables (none)

#### Functions

1. _GetPotentialVictims_: use the map’s WalkerSpawner and VehicleSpawner’s FindClasses function to find all Blueprint-generated child classes of Walker and CarlaWheeledVehicle. These are copied to an output file named TestVictims.txt in the .../UnrealEngine_4.18/carla/Unreal/CarlaUE4 directory.
    * Variables
        * _Output (string array)_: stores an array of strings to write to an output file. 
        * _IgnoreList (string array)_: contains the names of parent classes and other unnecessary classes that don’t need to be written.
    * Input (none)
    * Output (none)
2. _SpawnerCheck_: check the map to ensure a WalkerSpawner and VehicleSpawner Actor exist. If not, spawn them in; these Actors have functions that output all the child classes of a specified parent class.
    * Variables (none)
    * Input (none)
    * Output (none)

# ScenarioGen

_Summary_: it analyzes a text input containing tuples (see Section 2 of Documentation.odt) in order to initialize and construct multiple pairs of Actors or groups of Actors in the map. 

#### Global Variables

1. _StaticSkins (StaticMesh object reference array)_: the possible Static Meshes that a StaticActor can use. These are only given as an example; the user can add more to this array if desired.
2. _VictimTags (Name array)_: an array of Names that all the victim Actors spawned in with ScenarioGen will share. Currently, it only contains “BlutilityBorn” (to indicate the Actor was created with ScenarioGen). Other Names can be added to this variable.
3. _WallTags (Name array)_: similar to _VictimTags_, it is an array of names that barriers (used to corral the player to the road) spawned in with ScenarioGen will share. Currently, it only contains “BlutilityBorn” and “Wall.” Other Names can be added to this variable.