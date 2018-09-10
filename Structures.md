[Structures](https://wiki.unrealengine.com/Structs,_USTRUCTS(),_They%27re_Awesome) in the Unreal Engine 4 are simple objects that allow customized organization of data types. Each structure consists of one or more members, and the data type of its members can be any kind that is defined by the UE4. For the Trolley Mod, Structures (or Structs) primarily are used for organizing parameters for spawning functions and advanced manipulation of arrays.

# ArrayWrapper

_Summary_: since Blueprints in the UE4 do not support multi-dimensional arrays, _ArrayWrapper_ serves as a substitute with the same functionality. Specifically, it serves to create a 2D array of strings by having a string array as its member. Thus, an array of _ArrayWrapper_ structures functionally mimics a 2D string array.

#### Members

1. _Array (string array)_

# SpawnParams

_Summary_: organizes all the variables necessary to use the Actor spawning functions.

#### Members

1. _String_1 (string)_
2. _String_2 (string)_
3. _TestNumber (string)_
4. _Dictionary (Map of strings to Object class references)_
5. _Group_1 (Object class reference array)_
6. _Group_2 (Object class reference array)_
7. _AttributeList (ArrayWrapper Struct array)_
8. _Road (StaticMeshActor object reference)_

# Tuple

_Summary_: simply pairs two strings together as a tuple.

#### Members

1. _Member_1 (string)_
2. _Member_2 (string)_