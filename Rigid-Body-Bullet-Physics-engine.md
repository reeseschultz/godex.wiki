> ⚠️ 🔥 **DISCLAIMER** 🔥 ⚠️
>
> This is a work in progress feature that was published to give the possibility to early test it.
> Any feedback / bug report is welcome but keep in mind that this is subject to changes according to the received feedbacks. 

You can add physical properties to an [Entity](https://github.com/GodotECS/godex/wiki/Glossary#entity) by using the [component](https://github.com/GodotECS/godex/wiki/Glossary#Component) `BtRigidBody`. It has some properties like:
- The **Layer** Identifies the object type.
- The **Mask** Identifies the objects it want to collide with.
- The **Mass**
- The **Mode**
  - _Dynamic_: Physics simulation.
  - _Character_: Like _dynamic_ but can't rotate, (this is useful when you want to use a Rigid Body like a Character).
  - _Kinematic_: You, are in charge of moving it. Useful to implement Characters.
  - _Static_: Body that doesn't move.

## Create a Rigid Body
To create a Rigid Body you need to create a new [Entity](https://github.com/GodotECS/godex/wiki/Glossary#Entity) and add the [components](https://github.com/GodotECS/godex/wiki/Glossary#component):
- TransformComponent
- Rigid Body
- [Rigid Shape](https://github.com/GodotECS/godex/wiki/Shape-Bullet-Physics-engine)
- Mesh (Used to visualize it)

In addition you need to set the [Bullet Physics Systems](https://github.com/GodotECS/godex/wiki/Systems-Bullet-Physics-engine), though first let's quickly read about [Area](https://github.com/GodotECS/godex/wiki/Area-Bullet-Physics-engine).

➡️ Next chapter [Area](https://github.com/GodotECS/godex/wiki/Area-Bullet-Physics-engine)
