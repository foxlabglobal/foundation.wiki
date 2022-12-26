# Info

VariableFrameRatePhysicsSystem has fixed the following bugs:

  - RigidbodyCamera stuttering that follows
  - FixedUpdate among, Input.GetKeyDown(), Input.GetKeyUp()is sometimes unrecoverable

Specifically, it adjusts Time.fixedDeltaTime to Time.deltaTime every frame. 

# Type 

VariableFrameRatePhysicsSystem offers three FixedDeltaTimeTypes. Details for each are below:

    Fixed：
        Unity's original method. fixedDeltaTime is fixed and updated at 0.02(s)
        per frame 0 or more times FixedUpdaterun
    Variable：
        The method introduced in the Qiita article, fixedDeltaTime = deltaTime
        Example: If deltaTime is 0.017ms, set fixedDeltaTime to 0.017
        exactly once every frame FixedUpdaterun
    VariableWithSubStep：
        Variablelike fixedDeltaTime = deltaTime, but if deltaTime is too large, the precision of physics calculations will drop, so
        In that case, divide by the default fixedDeltaTime setting value and perform physics simulation multiple times
        Example: with the default fixedDeltaTime of 20ms,
            If deltaTime is 16ms, one frame executes FixedUpdate once for a total of 16ms
            If deltaTime is 33ms, 1 frame executes FixedUpdate twice for 20 + 13 ms
        every frame At least once FixedUpdaterun

The default setting is " Variable"is. 

# Setup

You can set the default method when starting the game. You can choose the starting fixedDeltaTime setting in the ScriptableObject under `Assets` > `Resources` was created by menu `Pancake` > `Create Frame Rate Preset`

# Usages

You can also change the settings in real time during the game with the code below. 

```csharp
VariableFrameRatePhysicsSystem.Type = VariableFrameRatePhysicsSystem.FixedDeltaTimeType.Fixed;
```

thanks @tsukimi_neko