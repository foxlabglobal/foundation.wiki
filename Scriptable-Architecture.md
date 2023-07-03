### What
Scriptable Objects are an immensely powerful yet often underutilized feature of Unity. Learn how to get the most out of this versatile data structure and build more extensible systems and data patterns. In this talk, Schell Games shares specific examples of how they have used the Scriptable Object for everything from a hierarchical state machine, to an event system, to a method of cross scene communication. [Video Source](
https://www.youtube.com/watch?v=raQ3iHhE_Kk).


Leverages the power of scriptable objects, which are native objects
from the Unity Engine. Scriptable objects are usually used for data storage.
However, because they are assets, they can be referenced by other assets
and are accessible at runtime and in editor. [See GDC talk of Ryan Hipple](https://www.youtube.com/watch?v=raQ3iHhE_Kk)


It was useful mostly for and while making Casual and Hyper casual game. Because the nature of these games is simple and the power of ScriptableObject is flexibility. For more complex games it can be hindered by the complexity spike due to the amount of scriptables generated and easy to lose control, but this can still be avoided by simply applying apply it to the part of the game where you want to reduce dependencies.


### Characteristic

#### Solve dependencies
Avoid coupling your classes by using a reference to a common Scriptable object as a bridge or by using Scriptable Events.
This is particularly true in the Hypercasual market for several reasons:
- Many features are enabled/disabled through independent AB Tests. Therefore, we want to avoid noisy code and hardcoding our features into the core of our game. Having them “hooked” with an independent architecture makes it easy to add or remove them.
-  Because you make a lot of games quickly, you want to reuse features as much as you can. Therefore, having features as “drag and drop” can be a huge time saver over the long run for things that generally don’t change too much across games

#### Efficiency
- Subscribe to what you need and have each class handle itself.
- Reduce code complexity.
- Avoid useless managers. Avoid creating new classes for simple behaviors
- Be able to debug visually and have the game react in real time


### Member

#### Scriptable Variable
A scriptable variable is a scriptable object of a certain type containing a value.
Example string variable look like:

![image](https://github.com/pancake-llc/heart/assets/44673303/dbea44b1-a571-48fd-a202-767f57f12b6a)

- `Value`: the current value of the variable. Can be changed in inspector, at runtime, by code or in unity events. Changing the value will trigger an event “OnValueChanged” that can be registered to by code. 

- `Debug Log Enabled`: if true, will log in the console whenever this value is changed.

- `Saved`: If true, the value of the variable will be saved to `Data` when it changes.

- `Default Value`: If “Saved” is true, then you can set a default value. This  is used the first time you load from `Data` if there is no save yet.

- `Reset On`: When is this variable reset (or loaded, if saved)?
   - `Scene Loaded`: Whenever a scene is loaded. Ignores Additive  scene loading. Use this if you want the variable to be reset if it is only used in a single scene.
   - `Application Start`: Reset once when the game starts. Useful if you want changes made to the variable to persist across scenes.

- `Is Clamped`: Specific to `FloatVariable` and `IntVariable`, gives you the ability to clamp it if you need.

- `Reset to initial value` which lets you quickly reset the value of the variable to the initial value.

* _Notes: In the Editor, ScriptableVariables automatically reset to their initial value (the value in the inspector before entering play mode) when exiting play mode._

To create a new variable, access via menu `Create` > `Pancake` > `Scriptable` > `ScriptableVariables`

![image](https://github.com/pancake-llc/heart/assets/44673303/1d8b0cfa-7ace-49f4-b3e4-a7b07581ee12)

Or via short-cut `Alt + 1`

![image](https://github.com/pancake-llc/heart/assets/44673303/079d0d3e-9e51-45fb-bb5e-ab612ba1042f)


Or use button create in property to create a new instance of that scriptable variable in the folder.

![image](https://github.com/pancake-llc/heart/assets/44673303/712a4f4a-ca2b-4e6d-938a-f05d38638232)




![image](https://github.com/pancake-llc/heart/assets/44673303/88e50f3e-5fe4-4541-a183-bcb9d9e483d2)






