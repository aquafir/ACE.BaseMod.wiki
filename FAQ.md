
## Why Harmony?

Harmony is a popular and tested choice for modding, with features for [organizing](https://harmony.pardeike.net/articles/annotations.html) and [ordering](https://harmony.pardeike.net/articles/priorities.html) patches.

It allows you to quickly compile and reload code in a live ACE server.  Instead of making changes to ACE, rebuilding the entire server, restarting, and reconnecting you can build your mod and load it with the `mod [f]ind` command.

Your code will be kept separate from ACE.  This makes it easy to keep up-to-date with the main branch of ACE, share code, and understand exactly what a mod is changing.

Since it compiles patches (into IL) it should be roughly as fast as if code changes had been made in ACE directly.

It's also a handy tool to learn.  I use [DotNetCorePlugins](https://github.com/natemcmaster/DotNetCorePlugins) directly in ACE, but you can use [bootstrappers/injectors](https://harmony.pardeike.net/articles/intro.html#bootstrapping-and-injection) to load Harmony patches into almost any other C# project.



## How Does Harmony Work?

It uses the information you supply to find the method it wants to patch, then replaces that with its own method that:

* Runs the `Prefixes`
	* Skips the rest of the method if requested
* Runs the original method (including [transpiled](https://harmony.pardeike.net/articles/patching-transpiler.html) code)
* Runs `Postfixes`
* All patch options have the ability to change the inputs and returned value of the patches method.

![[patch-logic.svg]]



## How Does the ModManager Work?

The `ModManager` adds a setting adds a few commands

## What Does Harmony Struggle With?

* Extending enums.  I'm not aware of a good way to do something like add an additional `PropertyInt` property.
* Large methods.  Harmony is best at adding stuff before or after a method.  You can [replace](https://github.com/aquafir/ACE.BaseMod/blob/master/Samples/Balance/Patches/HealingDifficulty.cs#L36) the functionality of a method and skip it or use a [transpiler](https://github.com/aquafir/ACE.BaseMod/tree/master/Samples/CleaveTranspiler), but that isn't ideal.
* Generic methods or generic classes are supposed to be tricky.
* You'll need reflection ([like this](https://github.com/aquafir/ACE.BaseMod/blob/master/Samples/Respawn/SpawnHelper.cs#L17)) to  to get access to private members in ACE.  
	* Where possible `nameof(Type.Member)` is used so you can find where something becomes incompatible with ACE, but inaccessible members are targeted with a string which won't give a compile-time error if ACE changes the names of things.
* There's probably a good way of going about it but I haven't looked into how to make it easy to add dependencies of a mod (e.g, [AngouriMath](https://am.angouri.org/)) without also adding them to ACE and building.
