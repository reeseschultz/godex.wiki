> ⚠️ 🔥 **DISCLAIMER** 🔥 ⚠️
>
> This is a work in progress feature that was published to give the possibility to early test it.
> Any feedback / bug report is welcome but keep in mind that this is subject to changes according to the received feedbacks.

### Multiple Spaces
Bullet physics ECS version, supports multiples physical worlds and those are stored inside the `BtSpaces` [Databags](https://github.com/GodotECS/godex/wiki/Glossary#Databag). The physical world is called _Space_ or _Physical Space_. The [Databag](https://github.com/GodotECS/godex/wiki/Glossary#Databag) `BtSpaces` supports up to 4 _Spaces_. Each _Space_ simulates the dynamics of its own set of Physical Bodies. Usually everything is done in the main world, but there are cases where have an additional _Space_, where to simulate something else, is a lot handy.

### BtSpaceMarker
The [Component](https://github.com/GodotECS/godex/wiki/Glossary#component) `BtSpaceMarker` can be used to specify on which Space the [Entity](https://github.com/GodotECS/godex/wiki/Glossary#entity) must be assigned. It's optional, and if you don't specify it the Physical Body is always add to the main (and default) Space.

➡️ Next chapter: [Rigid Body](https://github.com/GodotECS/godex/wiki/Rigid-Body-Bullet-Physics-engine)