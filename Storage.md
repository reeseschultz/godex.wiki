- [Storage](https://github.com/GodotECS/godex/wiki/Storage#storage)
- [In editor storage config](https://github.com/GodotECS/godex/wiki/Storage#in-editor-storage-config)
- [Steady storage](https://github.com/GodotECS/godex/wiki/Storage#steady-storage)
- [Shared Steady storage](https://github.com/GodotECS/godex/wiki/Storage#shared-steady-storage)

# Storage
In Godex all the data, like the [components](https://github.com/GodotECS/godex/wiki/Glossary#component) and the [databags](https://github.com/GodotECS/godex/wiki/Glossary#Databag) are stored inside the [World](https://github.com/GodotECS/godex/wiki/Glossary#World). The [World](https://github.com/GodotECS/godex/wiki/Glossary#World) organize and stores the [components](https://github.com/GodotECS/godex/wiki/Glossary#component) inside the [storage](https://github.com/GodotECS/godex/wiki/Glossary#storage); it has one storage per component type.

There are different storage type, each with a different behavior, and it's possible to specify the [storage](https://github.com/GodotECS/godex/wiki/Glossary#storage) method a [component](https://github.com/GodotECS/godex/wiki/Glossary#component) has to use.

- **DenseVectorStorage** This is the most used one. Iteration is really efficient and the data is stored contiguously. Add and remove data is fast.
- **BatchStorage** It's using the `DenseVector`, and in addition to the above allow to store more than 1 component of the same type per each [Entity](https://github.com/GodotECS/godex/wiki/Glossary#entity). This comes in two flavors: Static sized / Dynamic sized.
- **HierarchicalStorage** Used to implement the [Hierarchy mechanism](https://github.com/GodotECS/godex/wiki/Hierarchy), this one can be used when a component has to be combined with its parent; like for `TransformComponent`.
- **SteadyStorage** This storage allocates a pool of memory, that it uses to store its [components](https://github.com/GodotECS/godex/wiki/Glossary#component). The peculiarity of this storage is that once a component is created, its memory address never change until it's freed. Extraordinary useful to integrate non ECS libraries.
- **SharedSteadyStorage** This storage has the same properties of the _SteadyStorage_, but allow to share the same [component](https://github.com/GodotECS/godex/wiki/Glossary#component) between many entities. Extraordinary useful to integrate non ECS libraries.

# In editor storage config
Godex supports in editor storage config, so you can customize, per each component, exactly how the storage behaves:
![ezgif com-video-to-gif(8)](https://user-images.githubusercontent.com/8342599/111907413-77b2ec80-8a55-11eb-8cce-73253aadbba6.gif)


# Steady storage
The `SteadyStorage` main peculiarity is that the memory address of a [component](https://github.com/GodotECS/godex/wiki/Glossary#component) never changes. When integrating a library, this is a lot useful because it's possible to store the library objects directly inside a [component](https://github.com/GodotECS/godex/wiki/Glossary#component), so it will follow all the ECS rules: _even if the library is not ECS friendly_.

For example, `btRigidBody` is an _object_ of [Bullet Physics](https://github.com/bulletphysics/bullet3) that represent a RigidBody. Usually you create it using `new btRigidBody`: however, this would allocate the object somewhere in the memory. Thanks to this storage, I can allocate directly inside a component, in this way:
```c++
struct BtRigidBody {
	COMPONENT(BtRigidBody, SteadyStorage)

	btRigidBody body = btRigidBody(mass, nullptr, nullptr, btVector3(0.0, 0.0, 0.0));
};
```

The `RigidBodies` are now allocated near each other. Also, the library is now integrated in an ECS friendly way, so easily usable.

> 💡 Notice, thanks to the nature of ECS, the library is naturally decoupled from the rest of the Engine, but however directly used. Taking the best of both worlds, the boilerplate code is minimized.

> ⭐ This storage is also useful when you have to deal with big sized object, like images, audio files, etc... In all these case where the used memory is so big, you can use this storage to avoid memory movements.

## Shared Steady storage
The `SharedSteadyStorage` is the little brother of _SteadyStorage_. It has the additional feature that allow to share the same component between multiple `Entities`.

For example, many _RigidBody_ in [Bullet Physics](https://github.com/bulletphysics/bullet3) can share the exact same _Shape_. Here in Godex we use this storage to allow it, so we have the following component, that can be shared between multiple Entities.
```c++
struct BtRigidShape {
	COMPONENT(BtRigidShape, SharedSteadyStorage)

	btCollisionShape shape;
};
```

> 📝 The `SharedSteadyStorage` uses the `SID` (shared component id) parameter, to reference the component.

> 💡 The memory is handled and organized by Godex, so operate on this component is safe and efficient.

This feature is followed by an in editor UI, that allow to handle the shared component as usually it's done in Godot:

![ezgif com-video-to-gif(12)](https://user-images.githubusercontent.com/8342599/111906174-9ada9d80-8a4f-11eb-9d05-abdd12cb6982.gif)