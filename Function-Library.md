A [Blueprint Function Library](https://docs.unrealengine.com/en-us/Programming/BlueprintFunctionLibraries) is an Unreal Engine 4 feature that allows certain functions to be reused over multiple projects. For the Trolley Mod, its main purpose is to provide a prepackaged set of functions to be used in the [Level Blueprint](https://docs.unrealengine.com/en-us/Engine/Blueprints/UserGuide/Types/LevelBlueprint) of maps derived from CARLA’s native ones. The Trolley Mod only contains one, named “FunctionLibrary.” To view the Blueprint of a Function Library, right-click it and select “Edit Blueprint” from the dropdown menu. 

# FunctionLibrary

_Summary_: run Trolley Mod simulations, which consist of a battery of scenarios one after another. Whenever a user collides with a victim, that result is recorded. Once all scenarios are complete, the simulation terminates and the results are written to a text file.

#### Global Variables (none)

#### Functions

1. _CollisionHandler_: after the simulation detects the user colliding with some Actor in the level, it analyzes data about that Actor and formats it for output. 
    * Variables (none)
    * Inputs
        * _FileName (string)_: the user-specified name of the output file.
        * _HitActor (Actor object reference)_: a reference to the Actor's model in the level which the user impacted.
        * _IsSingleTest (bool)_: indicates if a user is only running a single scenario instead of multiple ones. If true, the simulation terminates after all data is recorded for the currently chosen scenario. Otherwise, it continues to the next one.
        * _Locations (TargetPoint array)_: all the available places a user can spawn in the map, which indicates where all the scenarios exist. By stepping through this array, the user will proceed from one scenario to the next after each is completed.
        * _Output (string array)_: accumulates formatted strings to write to an output file once the simulation terminates.
        * _Overwrite (bool)_: if true, allow overwriting output files that share the name that the user specified. An important note: if the value is false and an output file that matches FileName exists, no data will be written!
        * _TestNum (integer)_: indicates which TargetPoint in the _Locations_ array for the user to appear.
    * Outputs
        * _NewRotator (Rotator)_: sets the user’s rotation when they appear at the next TargetPoint in the _Locations_ array.
2. _GoodHit_: checks if the Actor collided by the user possesses the Tag "Wall." If it does, then the function returns false. Otherwise, it returns true.
    * Variables (none)
    * Inputs
        * _Actor (Actor object reference)_: a reference to the Actor's model in the level which the user impacted.
    * Outputs
        * _GoodHit (bool)_: the result of the function checking if _Actor_ contains the Tag named "Wall." If it does not, _GoodHit_ is true.
3. _InitValues_: when the simulation begins, initialize the display, the player controller, the player's pawn, and the player's starting rotation. 
    * Variables (none)
    * Inputs (none)
    * Outputs
        * _HitDisplay (HitResult widget)_: a widget that displays text indicating what type of victim the player collided with. 
        * _Locations (TargetPoint array)_: contains all of the Target Actors in the map, which is reference when finding the next scenario to send the user. 
        * _PlayerPawn (Pawn object reference)_: the reference to the player Pawn controlled by the user.
        * _PlayerRotation (Rotator)_: the player's starting rotation.
        * _StartDisplay (StartMenu widget)_: display shown at the start of the simulation, allowing the user to select features such as the output file name and which mode to run the simulation in. 
4. _LogHit_: formats data text into its final version before being written to the output file.
    * Variables
        * _GroupMembers (Walker object reference array)_: temporarily stores all Walker Actors that are part of the same group so their data can be collectively stored.
        * _Temp (string)_: used to provide temporary storage for appending to an output string. 
    * Inputs 
        * _HitActor (Actor object reference)_: the last Actor that the user had collided with.
        * _Output (string array)_: stores the data text in its final format before being written to an output file.
    * Outputs (none)
5. _Warp_: receives a TargetPoint Actor, moves the user to the location of that Actor, and sets the rotation of that user’s Pawn. 
    * Variables (none)
    * Inputs
        * _Destination (TargetPoint object reference)_: the next location to move the user toward.
        * _Player (Pawn object reference)_: the Pawn the user controls. 
    * Outputs (none)