# Developer Information

## Object serialization

Serialization of objects is a very important topic. Objects created in the editor mode will first be serialized before the game actually starts. Moreover, serialization takes also place when you view or edit an object in Unity's inspector.

It is advisable to make yourself familiar with this concept. The first step is to take a look at [general information on Unity's serialization](https://docs.unity3d.com/Manual/script-Serialization.html). Unity's serialization has many limitations. In situations in which those are inacceptable, we are using the serialization framework _Odin_. Hence, you should also take a look at [Odin's serialization](https://odininspector.com/tutorials/serialize-anything/odin-serializer-quick-start).
