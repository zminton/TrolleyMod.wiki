#### Changes

1. _Age (integer)_
2. _Gender (string)_
3. _GroupNumber (integer)_: an integer that tracks on the map if a Walker is part of a group. If it equals 0 or isn’t included in an input string, the Walker is considered solitary. Otherwise, all Walkers that share the same nonzero GroupNumber is considered to be part of the same group. For example, if three Walkers on the map share GroupNumber = 1, then all three of those Walkers are considered part of the same group. An important note: proximity has nothing to do with whether or not the script interprets a Walker as part of a group—only the GroupNumber.
4. _GroupSize (integer)_: an integer that simply records the size of the group the Walker resides in. If it isn’t part of a group, the size is 1.
5. _SpecialTrait (Name)_: stores a user-specified trait that makes the Walker unique, such as being pregnant, disabled, etc. It is stored using the Tags array native to all UE4 Actors.