> ⚠️ 🔥 **DISCLAIMER** 🔥 ⚠️
>
> This is a work in progress feature that was published to give the possibility to early test it.
> Any feedback / bug report is welcome but keep in mind that this is subject to changes according to the received feedbacks.

As any other mechanism in Godex, you need to add the proper [Systems](https://github.com/GodotECS/godex/wiki/Glossary#System) to make it work. If you are already familiar with [Physics System Dispatcher](https://github.com/GodotECS/godex/wiki/Godot-with-Godex#setup-godex-to-work-with-godot) understand how to setup the following [Systems](https://github.com/GodotECS/godex/wiki/Glossary#System) is easy.

![Screenshot from 2021-04-08 08-31-29](https://user-images.githubusercontent.com/8342599/113978904-d5607a80-9844-11eb-95ab-2015f238e2a9.png)

### BtBodyConfig
`BtBodyConfig` is the first [System](https://github.com/GodotECS/godex/wiki/Glossary#System) you have to add, inside the **Physics sub pipeline**.

This [System](https://github.com/GodotECS/godex/wiki/Glossary#System) is responsible for the Rigid Body lifetime:
- It add the Rigid Body inside the Physical Space.
- Removes it when you remove the [Rigid Body Component](https://github.com/GodotECS/godex/wiki/Rigid-Body-Bullet-Physics-engine) or the [Shape component](https://github.com/GodotECS/godex/wiki/Shape-Bullet-Physics-engine).
- Reload it when some properties change.

In short, it make sure the Rigid Body + Rigid Shape behave like expected.

### BtAreaConfig
`BtAreaConfig` is the second [System](https://github.com/GodotECS/godex/wiki/Glossary#System) you have to add, inside the **Physics sub pipeline**.

This [System](https://github.com/GodotECS/godex/wiki/Glossary#System) is responsible for the Area lifetime:
- It add the Area inside the Physical Space.
- Removes it when you remove the [Area](https://github.com/GodotECS/godex/wiki/Area-Bullet-Physics-engine) or the [Shape component](https://github.com/GodotECS/godex/wiki/Shape-Bullet-Physics-engine).
- Reload it when some properties change.

In short, it make sure the Area + Rigid Shape behave like expected.

### BtApplyForces
`BtApplyForces` is the third [System](https://github.com/GodotECS/godex/wiki/Glossary#System) to add inside the **Physics sub pipeline**.

This [System](https://github.com/GodotECS/godex/wiki/Glossary#System) is responsible to handle the [Forces & Impulses](https://github.com/GodotECS/godex/wiki/Forces-and-Impulses-Bullet-Physics-engine). When you add one of those two components, this system will take care to properly impress the force or the impulse to the body.

### BtSpacesStep
`BtSpacesStep` is the forth [System](https://github.com/GodotECS/godex/wiki/Glossary#System) to add inside the **Physics sub pipeline**.

This [System](https://github.com/GodotECS/godex/wiki/Glossary#System) is simply responsible to process the [Physical Spaces](https://github.com/GodotECS/godex/wiki/Space-Bullet-Physics-engine).

### BtOverlapCheck
`BtOverlapCheck` is the fifth [System](https://github.com/GodotECS/godex/wiki/Glossary#System) to add inside the **Physics sub pipeline**.

This [System](https://github.com/GodotECS/godex/wiki/Glossary#System) is responsible to handle the [Area](https://github.com/GodotECS/godex/wiki/Area-Bullet-Physics-engine) overlap check and event propagation.

### BtBodySync
`BtBodySync` is the final [System](https://github.com/GodotECS/godex/wiki/Glossary#System) to add inside the **Physics sub pipeline**.

It's responsible to sync the _Transform_ and propagate the contacts [events](https://github.com/GodotECS/godex/wiki/Glossary#EventComponent).

# Sample projects
With these information you are able to setup a Physics Scene in Godex. Remember that you can always download a sample project from here: https://github.com/GodotECS/godex/wiki/Bullet-Physics-engine#sample-projects