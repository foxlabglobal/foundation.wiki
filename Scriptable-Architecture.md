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

![image](https://github.com/pancake-llc/heart/assets/44673303/88e50f3e-5fe4-4541-a183-bcb9d9e483d2)
