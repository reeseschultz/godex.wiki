Assuming you already have Godex compiled (if not, you can [follow this wiki](https://github.com/GodotECS/godex/wiki/Compiling)) let's create a new project.

You can create a new Godex project, like you usually do with Godot. Opening it, you will find something like this:
![Screenshot from 2021-01-12 10-32-28](https://user-images.githubusercontent.com/8342599/104296170-9d55cf80-54c1-11eb-8210-23f28860ad11.png)


It's familiar, isn't it? Just notice the new editor tab `WorldECS` on top.

## Let's add a `WorldECS`.

Godex, being and ECS module, stores its `Component`s and `DataBag`s inside a **World** ([more info ℹ️](https://github.com/SanderMertens/ecs-faq#World)). To add a **World** in your scene, you just have to add the node `WorldECS`:

![Screenshot from 2021-01-12 10-38-42](https://user-images.githubusercontent.com/8342599/104296776-5e744980-54c2-11eb-91d0-c8432e4b4db7.png)

Automatically, that world will be set as active and all the `Component` storages and `DataBag`s will be automatically stored in that world.

## Create out first `Entity`.
To add an entity, you can add a new `Entity` node:

![Screenshot from 2021-01-12 10-43-50](https://user-images.githubusercontent.com/8342599/104297373-14d82e80-54c3-11eb-89ec-a8eda955b4c6.png)

> ⭐ **Note:** It's not important put your entities under the `WorldECS` node. The `WorldECS` node is globally registered, it works exactly like the `WorldEnvironment` you already know.

An `Entity` is nothing more than a bare container ([more info ℹ️](https://github.com/SanderMertens/ecs-faq#entity)); Its behaviour is defined by its components that you can add using the inspector at your right side:
![Screenshot from 2021-01-12 10-49-48](https://user-images.githubusercontent.com/8342599/104298318-1c4c0780-54c4-11eb-954f-1a3cdb5e5725.png)

Add two `Component`s to it: The `MeshComponent` and the `TransformComponent`. You should have something like this:
![Screenshot from 2021-01-12 11-00-10](https://user-images.githubusercontent.com/8342599/104299506-992bb100-54c5-11eb-9cf3-a9102646daed.png)

> 💡 Make sure to set a `Mesh` (if you want a material: assign it directly on the `Mesh`; right now it's not fully implemented the material override and the UI to create a material is not fully working so create it and then drag and drop [It will be fixed soon 🤞]).

## Compose the pipeline.
If you try to play the scene, you will have a black screen: not only because the camera is missing but also because there are not systems in the `WorldECS`, so nothing is running. Let's fix it.

Click on the `WorldECS`, it will open the editor where you can create a new pipeline:
1. Add a new pipeline.
2. Rename it.
3. Set as active pipeline.

![Screenshot from 2021-01-12 11-15-47](https://user-images.githubusercontent.com/8342599/104301278-bc576000-54c7-11eb-8ac4-70eeb6d377cc.png)

Time to add the `System`s we need. Click on the button **Add System**, and add the systems:
- `ScenarioManagerSystem`
- `MeshUpdaterSystem`
- `MeshTransformUpdaterSystem`

![Screenshot from 2021-01-12 11-19-08](https://user-images.githubusercontent.com/8342599/104301746-49021e00-54c8-11eb-9d19-1f2ffbf06683.png)

Put a `Camera` and a `Directional Light` on the scene:

![Screenshot from 2021-01-24 18-30-34](https://user-images.githubusercontent.com/8342599/105638318-4dd4b380-5e72-11eb-8024-6455bb962aaa.png)

Play the scene, and voila! Your first ECS cube 😃🤟

![Screenshot from 2021-01-12 11-25-19](https://user-images.githubusercontent.com/8342599/104302321-ea896f80-54c8-11eb-84bc-cc298e67b5dc.png)

You can download the created project here: [HelloWorldECS.zip](https://github.com/GodotECS/godex/files/5801408/HelloWorldECS.zip)

⬅️ ➡️ **Godot** and **Godex** can be used at the same time, more details on the [Next page](https://github.com/GodotECS/godex/wiki/Godot-with-Godex)