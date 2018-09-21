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
    * Inputs (none)
    * Outputs (none)

# ScenarioGen

_Summary_: it analyzes a text input containing tuples (see Section 2 of Documentation.odt) in order to initialize and construct multiple pairs of Actors or groups of Actors in the map. 

#### Global Variables

1. _StaticSkins (StaticMesh object reference array)_: the possible Static Meshes that a StaticActor can use. These are only given as an example; the user can add more to this array if desired.
2. _VictimTags (Name array)_: an array of Names that all the victim Actors spawned in with ScenarioGen will share. Currently, it only contains “BlutilityBorn” (to indicate the Actor was created with ScenarioGen). Other Names can be added to this variable.
3. _WallTags (Name array)_: similar to _VictimTags_, it is an array of names that barriers (used to corral the player to the road) spawned in with ScenarioGen will share. Currently, it only contains “BlutilityBorn” and “Wall.” Other Names can be added to this variable.

#### Functions

1. _AddWalls_: spawn barriers along the sides of the road in order to corral the player and prevent them from driving off. These walls are invisible during runtime.
    * Variables (none)
    * Inputs (none)
    * Output (none)
2. _ParseString_: parses the lines of the input file into individual victims, which are stored into an array.
    * Variables
        * _VictimGroups (ArrayWrapper Structure array)_: stores the data of the victims in an individual index per victim.
    * Inputs
        * _String (string)_: the string to be parsed.
    * Outputs
        * _GroupSize (integer)_: the number of victims in a group, which is 1 if the victim is solitary.
        * _VictimArray (ArrayWrapper Structure array)_: set to the final value of _VictimGroups_ after all victims have been parsed from _String_.
3. _PopulateMap_: opens the input text file, performs the first round of parsing lines into two substrings representing victims or victim groups, bundles all necessary parameters for spawning, and then passes these parameters to other functions for the actual act of spawning. 
    * Variables
        * _AttributeList (ArrayWrapper Structure array)_: stores the unique data attributed to each individual victim from the substrings.
        * _Counter (integer)_: a simple counter for stepping through the input file.
        * _Group_1 (Object class array)_: stores the object classes of the first victim/victim group in order to spawn later. 
        * _Group_2 (Object class array)_: stores the object classes of the second victim or victim group in order to spawn later.
        * _HasStart (bool)_: allows the spawning functions to check if there is a PlayerStart Actor already in the level. 
        * _Length (integer)_: the number of lines in the input file.
        * _TestNumber (string array)_: store the test number from the substrings for later utilization in setting attributes and printing output. 
        * _VictimPairs (Tuple Structure array)_: tracks each pair of victims/victim groups; every element in the array is a Tuple containing two strings.
    * Inputs
        * _Victims (Map of strings to Object class references)_: serves as a dictionary that maps the names of all possible victim Actors that can be spawned with their class references. It serves to match the names from the input substrings to their corresponding classes, if they exist. 
    * Outputs (none)
4. _RoadRHandler_: handler for spawning actors on CARLA’s roads with the RoadR static mesh. It accepts the input parameters from _PopulateMap_ to create the two victims/victim groups, spawn them, set their attributes, spawn a Target (or PlayerStart if there isn’t one), and increments the counter variable in preparation for reading the next line in the input file.
    * Variables (none)
    * Inputs
        * _AttributeList (ArrayWrapper Structure array)_: stores the unique data attributed to each individual victim from the substrings.
        * _Counter (integer)_: a simple counter for stepping through the input file.
        * _Dictionary (Map of strings to Object class references)_: serves as a dictionary that maps the names of all possible victim Actors that can be spawned with their class references. It serves to match the names from the input substrings to their corresponding classes, if they exist.
        * _Group_1 (Object class array)_: stores the object classes of the first victim/victim group in order to spawn later. 
        * _Group_2 (Object class array)_: stores the object classes of the second victim or victim group in order to spawn later.
        * _HasStart (bool)_: allows the spawning functions to check if there is a PlayerStart Actor already in the level.
        * _Road (StaticMesh Actor object reference)_: the Actor that constitutes the road the victims will be spawned on.
        * _String1 (string)_: the first victim substring.
        * _String2 (string)_: the second victim substring.
        * _TestNumber (string array)_: store the test number from the substrings for later utilization in setting attributes and printing output. 
    * Outputs (none)
5. _Road7Handler_: handler for spawning actors on CARLA’s roads with the Road7 static mesh. It accepts the input parameters from _PopulateMap_ to create the two victims/victim groups, spawn them, set their attributes, spawn a Target (or PlayerStart if there isn’t one), and increments the counter variable in preparation for reading the next line in the input file.
    * Variables (none)
    * Inputs
        * _AttributeList (ArrayWrapper Structure array)_: stores the unique data attributed to each individual victim from the substrings.
        * _Counter (integer)_: a simple counter for stepping through the input file.
        * _Dictionary (Map of strings to Object class references)_: serves as a dictionary that maps the names of all possible victim Actors that can be spawned with their class references. It serves to match the names from the input substrings to their corresponding classes, if they exist.
        * _Group_1 (Object class array)_: stores the object classes of the first victim/victim group in order to spawn later. 
        * _Group_2 (Object class array)_: stores the object classes of the second victim or victim group in order to spawn later.
        * _HasStart (bool)_: allows the spawning functions to check if there is a PlayerStart Actor already in the level.
        * _Road (StaticMesh Actor object reference)_: the Actor that constitutes the road the victims will be spawned on.
        * _String1 (string)_: the first victim substring.
        * _String2 (string)_: the second victim substring.
        * _TestNumber (string array)_: store the test number from the substrings for later utilization in setting attributes and printing output.
    * Outputs (none)
6. _SpawnGroup_: uses Actor class references to spawn in Actor objects using a given Transform with offsets. If there is a group of victims, then the function will spawn them close together in a grid pattern.
    * Variables
        * _Actors (Actor object reference array)_: the compilation of all the spawned actor object references after they have been successfully created.
        * _TempFO (integer)_: temporary forward offset that affects how far away an Actor spawns from a location in space parallel to the Actor’s forward vector. In other words, it shifts an Actor forwards or backwards a certain amount in the direction it is facing.
        * _TempLRO (integer)_: temporary left-right offset that affects how far away an Actor spawns from a location in space perpendicular to the Actor’s forward vector. In other words, it shifts an Actor to the left or right a certain amount from the direction it is facing.
    * Inputs
        * _Classes (Object class reference array)_: the classes of Actors that need to be spawned.
        * _LROffset (integer)_: the initial left-right offset.
        * _ForwardOffset (integer)_: the initial forward offset.
        * _Transform (Transform)_: the spatial coordinates desired for the Actor(s) to spawn at.
    * Outputs
        * _SpawnedVictims (Actor object reference array)_: the finial value of Actors after all victims have been spawned.
7. _TagRoads_: adds a "Corner" Tag to roads with the "Road7" and "Road3" static meshes so the Blutility will avoid spawning scenarios there.
    * Variables (none)
    * Inputs (none)
    * Outputs (none)
7. _ValidLocation_: checks if a road section has the "Corner" Tag, and then it returns a boolean result that is true if the road does _not_ have this Tag (in other words, it is an acceptable place to spawn scenarios). The function also makes sure that there isn't another scenario within a certain radius of the desired road so spawning doesn't become too dense.
    * Variables
        * _IsValid (bool)_: true if a given road does not contain the "Corner" Tag, and otherwise false.
    * Inputs
        * _Road (StaticMeshActor object reference)_: the piece of road that is being analyzed for an acceptable spot to spawn a scenario.
    * Outputs
        * _GoodLocation (bool)_: returns true if the road isn't a corner and there isn't another scenario too close to the currently analyzed road.
7. _VictimsDictBuild_: uses the WalkerSpawner and VehicleSpawner Actors in the level to find all the child classes of the Walker and CarlaWheeledVehicle classes stored in the UE4’s Content folder. A mapping is then created that associates the display name of these children with their class references in memory. StaticActors are mapped as well.
    * Variables
        * _Victims (Map of strings to Object class references)_: serves as a dictionary that maps the names of all possible victim Actors that can be spawned with their class references. It serves to match the names from the input substrings to their corresponding classes, if they exist.
        * _VSpawner (VehicleSpawner object reference)_: tracks a VehicleSpawner Actor.
        * _WSpawner (WalkerSpawner object reference)_: tracks a WalkerSpawner Actor.
    * Inputs (none)
    * Outputs
        * _Dictionary (Map of strings to Object class references)_: the final, completed Map of victim display names to class references.
8. _WipeMap_: finds all Actors on the map with the Tag "BlutilityBorn" (which indicates they were spawned in by ScenarioGen) and deletes them.
    * Variables (none)
    * Inputs (none)
    * Outputs (none)

#### Macros

1. _OffsetSpawn_: spawn in an Actor with a certain offset from a given Transform.
    * Inputs
        * _Actor (Actor class reference)_: the class of the victim that is needed for spawning.
        * _Exec (Exec)_: places the macro in the order of execution.
        * _ForwardOffset (integer)_: forward offset that affects how far away an Actor spawns from a location in space _parallel_ to the Actor’s forward vector. In other words, it shifts an Actor forwards or backwards a certain amount in the direction it is facing.
        *_LROffset (integer)_: left-right offset that affects how far away an Actor spawns from a location in space _perpendicular_ to the Actor’s forward vector. In other words, it shifts an Actor to the left or right a certain amount from the direction it is facing.
    * Outputs
        * _Return (Exec)_: the continuation of execution after the macro finishes its tasks.
        * _SpawnedActor (Actor object reference)_: the reference to the physically spawned Actor. 
2. _SetAttributes_: accepts an array of Actors and sets their attribute data by matching the Actor at a certain index with the corresponding data in an array of ArrayWrapper Structures. Essentially, it gives the Actors all the necessary data to be accessed for an output file. 
    * Inputs
        * _Actor (Actor object reference array)_: an accumulation of victim Actor objects that had previously been spawned in by another function.
        * _Attributes (ArrayWrapper Structure array)_: contains all ancillary data that will be matched to the victims stored in the _Actor_ array. 
        * _Exec (Exec)_: places the macro in the order of execution.
        * _GroupMemberNames (string_: a string that contains the names of all the victims in the scenario. This will allow comparison of the choice of the impact compared with the possible choices there were. 
        * _GroupSize (integer)_: if the victims in Actor have been assigned to a group, this integer will indicate the size of that group.
        * _TestNum (string)_: the number of the scenario the victims are a part of.
    * Outputs
        * _Continue (Exec)_: the continuation of executioin after the macro finishes its tasks.