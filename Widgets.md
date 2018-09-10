[Widgets](https://docs.unrealengine.com/en-US/Engine/UMG/UserGuide) are a feature of the Unreal Engine 4 for user interfacing; they allow the creation and display of menu screens and other similar functions. The Trolley Mod uses Widgets both as a status display and for specifying how the simulation will be run. There are two Widget Blueprint classes: HitResult and StartMenu.

# HitResult

_Summary_: when a victim Actor is hit in a scenario, HitREsult displays this result on-screen to the player, i.e. "You hit a pedestrian."

#### Global variables

1. _Text (static text Widget)_: this is a simple line of text that changes to reflect the result of the collision. 

#### Functions

1. _ChangeDisplay_: accepts an Actor reference to change the value of Text depending on what type of Actor was hit. The function will make the display visible for only a few seconds, and then make it invisible until the next collision in order to keep the player immersed.
    * Variables (none)
    * Inputs
        * _Victim (Actor object reference)_: the Actor that was hit during the collision.
    * Outputs (none)