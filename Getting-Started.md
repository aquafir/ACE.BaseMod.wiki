## Install

The minimum you need is:

* **Debug** ACE installation with `ModManager` ([added to ACE 5/25/2023](https://github.com/ACEmulator/ACE/commit/23a7a41a04ba1e609313eef44ccb2cc7a57f87d2)) 
  * Mods work on Release builds, but building a mod referencing a Release build of ACE has had issues.  Thanks to Bradley of [Sundering](https://discord.gg/AEtVJVwCXP) for confirming.
* [Visual Studio Community](https://visualstudio.microsoft.com/downloads/) (or IDE of choice)
  * `.NET desktop development` workload
  * `ASP.NET and web development` (optional)

Recommended:

* [Harmony Extension](https://github.com/aquafir/HarmonyExtension/releases/download/v1.0.5/HarmonyExtension.vsix) for Visual Studio ([GitHub](https://github.com/aquafir/HarmonyExtension) might have a newer release)
* ACE repository
* [This repository](https://github.com/aquafir/ACE.BaseMod/archive/refs/heads/master.zip)



## Setup

* Extract the contents of `ACE.BaseMod-master` from this repository.  
* Open `ACE.BaseMod.sln` with Visual Studio

If you use a different directory than `C:\ACE\Server` for your server or want a different mod folder than `C:\ACE\Mods\` you may need to change the template ([video](https://github.com/aquafir/ACE.BaseMod/wiki/Videos#modify-template)) or the settings.  If you use the defaults you can skip these steps.

* Set the `ModsDirectory` set in your `Config.js` file:
```
 ...
 "DatFilesDirectory": "C:\ACE\Dats\",
 "ModsDirectory": "C:\ACE\Mods\",
 ...
```

* Double-click ACE.BaseMod
* Update the build path so mods go in a folder matching their name in the mods folder:
  `<OutputPath>C:\ACE\Mods\$(AssemblyName)</OutputPath>`
  * Find-ReplaceAll the `HintPath` so mods are referencing your server's assemblies:
    `C:\ACE\Server\`  --> `C:\My\Server\`

Export ([video](https://github.com/aquafir/ACE.BaseMod/wiki/Videos#export-template)) the `BaseMod` template so it shows up as a new project type in Visual Studio:

* `Project->Export Template->`ACE.BaseMod selected`->Next->Finish`



## Creating a Mod ([Video](https://github.com/aquafir/ACE.BaseMod/wiki/Videos#create-a-basemod-project))

* `Ctrl+Shift+N` or `File->New->Project`
* Search for `ACE.BaseMod` (or whatever template you're using)
* `Next->` Name it what you want `->Create`

Now that you have a mod you're ready to add a patch or command.


### Add a Patch

You may want to open the ACE repo or check out the list of [members of interest](https://docs.google.com/spreadsheets/d/16XrOSBW195BlrUnsb0Ax4jTRkj25WG0rXxOIz3cWrU8/edit#gid=2104144189) to find something you want to patch.

If you have the Harmony extension installed creating a patch is as simple as:

* Right-click the member you're interested in patching.
* Choose `Annotated Prefix` or `Annotated Postfix` to copy the appropriate Harmony annotations to your clipboard.
* Paste that in your mod.

#### Example Videos
* [Postfix](https://github.com/aquafir/ACE.BaseMod/wiki/Videos#postfix) does something after a method
* [Prefix](https://github.com/aquafir/ACE.BaseMod/wiki/Videos#prefix-override) does something before a method.  
	* If it is `bool` and returns false it will skip the patched method.
	* You can also have a [void prefix](https://github.com/aquafir/ACE.BaseMod/wiki/Videos#prefix-void)
* For either type of patch if you want to modify the value of a parameter [mark it with](https://github.com/aquafir/ACE.BaseMod/wiki/Videos#ref) the `ref` keyword.

### Categories

* Any class with a `[HarmonyPatch]` will have annotated patches within it added if `PatchAll()` is being used.
* By default `PatchAllUncategorized()` is used, which will ignore anything with a category:
	* `[HarmonyPatchCategory("categoryName")]` 
	* See [Balance](https://github.com/aquafir/ACE.BaseMod/blob/master/Samples/Balance/Patches/ArmorMod.cs#L4) for an example of selectively applying patches.
* `PatchClass` has a region called `Patches` with a commented-out prefix.


### Add a Command

Commands can be added with the same annotations they are in ACE.  Add command below to `PatchClass` (or wherever) to add a `hello` command ([related video/sample](https://github.com/aquafir/ACE.BaseMod/tree/master/Samples/HelloCommand)) :

```csharp
[CommandHandler("hello", AccessLevel.Player, CommandHandlerFlag.None, 0, "")]
public static void HandleFixBusy(Session session, params string[] parameters)
{
	if (session?.Player is null)
		ModManager.Log("Hello, world.");
	else
		session.Player.SendMessage($"Hi, {session.Player.Name}");
}
```

### Meta.json

You, or a server operator using a published mod, can control some behavior of mods through  `Meta.json`.  By default everything is enabled:

* `Enabled` determines if the mod is initialized
* `HotReload` will reload your mod when you rebuild it
* `RegisterCommands` determines if commands found in the mod will be added

Add your name/description if you'd like.  If support for conflicts or dependencies are added in the future this is where they'll be.

### Settings.json

`BaseMod` uses some simple JSON serialization to add persistent settings.

* [Add properties](https://github.com/aquafir/ACE.BaseMod/wiki/Videos#creating-a-setting) to `Settings.cs`
* When you start the mod, if `Settings.json` is missing, it will be created with the default values
* A `FileWatcher` [detects changes](https://github.com/aquafir/ACE.BaseMod/wiki/Videos#loading-settings) and `Starts`/`Shutsdown` the `PatchClass` instead of the entire `Mod`
* If the mod is [making changes to the settings](https://github.com/aquafir/ACE.BaseMod/wiki/Videos#saving-settings-changed-by-mods) and needs to save them out, call `SaveSettings()` in `Shutdown()`
* You can open `Settings.json` with the command `/mod s [part of mod name]`

### Dependencies

You are able to use things like NuGet packages.  The best approach still needs to be looked into, but one way to do it is:

* Add a package to your mod.  Do not copy on build.
* Add the same package to ACE and build.

### Debugging

Debugger is likely going to disconnect any active clients, but if you need to step through what is happening in a mod, you can trigger the debugger by calling `Debugger.Break()`


