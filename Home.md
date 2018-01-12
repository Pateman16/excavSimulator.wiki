Welcome to the excavSimulator wiki!

To run the Unity game you'll have to have Unity installed. [Unity download](https://unity3d.com/get-unity/download)

The excavator simulator runs on the Scripting runtime version: Experimental(.NET 4.6 Equivalent)
and the API compatibility level of .NET 2.0 Subset. 
To change this in Unity: File->Build settings->Player settings-> choose the options mentioned above.
On the same location you can manage if you want the VR enabled or not.

As soon as the game starts it will try to start the other process[CanOpenBus.py](https://github.com/Pateman16/CANopenMasterPlatform) and start sending the pitch, roll and yaw values to that process.

See [CanMaster repository](https://github.com/Pateman16/CANopenMasterPlatform) for more information about how that works.
