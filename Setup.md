Godex is a Godot Engine cross platform static module; compiled with the engine core to guarantee a better integration and better compiler optimization.

To compile Godot with Godex, you need to copy the Godex module in Godot and compile the engine as usual ⭐.
>⭐ note the `Step 3` you need to apply a patch to Godot, before be able to use Godex.

Let's do it step by step.

### Godot & Godex compilation

In the following steps I'll use `git submodule` but you can simply copy __./godex__ in __./godot/modules__ or use the new [custom module](https://docs.godotengine.org/en/stable/development/cpp/custom_modules_in_cpp.html) feature.

### Step 1, clone godot.
```
cd ./your/workspace/dir
git clone https://github.com/godotengine/godot
```
**Note:** The tested Godot version is [Check on README.md](https://github.com/GodotECS/godex#the-tested-godot-version), please open an issue if the current master is not working or doesn't compile.

### Step 2, clone Godex.
Within your _just cloned Godot_ directory, let's add _Godex_ as sub module.
```
cd ./godot
git submodule add https://github.com/GodotECS/godex.git modules/godex
```
> In alternative you can just download [Godex](https://github.com/GodotECS/godex.git) and copy its content into the Godot `modules` directory.


### Step 3, Custom iterator patch.
To guarantee a low level integration, is necessary to add a custom iterator in Godot [link to proposal](https://github.com/godotengine/godot-proposals/issues/1592).

This feature is not yet available in Godot, you can introduce it in you local branch by applying the following git patch:
```
# Within the godot directory
git apply modules/godex/patches/add_custom_iterator.patch --reject --ignore-space-change --ignore-whitespace
```

### Step 4, Godot compilation.
At this point everything is ready to be compiled using `scons` ([How To Compile Godot](https://docs.godotengine.org/en/latest/development/compiling/)):
```
# Linux
scons platform=linuxbsd

# Windows
scons platform=windows

# Osx
scons platform=osx
```

⬅️ ➡️ Consult the [Glossary](https://github.com/GodotECS/godex/wiki/Glossary) or if you are already familiar with most of the terms jump to the next page [Create Godex Project](https://github.com/GodotECS/godex/wiki/Create-a-new-Godex-Project)