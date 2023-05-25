## Install

The minimum you need is:

* ACE installation with `ModManager` from [my fork](https://github.com/aquafir/ACE/tree/feat_mods) 
* [Visual Studio Community](https://visualstudio.microsoft.com/downloads/) (or IDE of choice)
  * `.NET desktop development` workload
  * `ASP.NET and web development` (optional)

Recommended
* [Harmony Extension](https://github.com/aquafir/HarmonyExtension/releases/download/v1.0.5/HarmonyExtension.vsix) for Visual Studio ([GitHub](https://github.com/aquafir/HarmonyExtension) might have a newer release)
* [VS Code](https://code.visualstudio.com/Download)
  * [Polyglot Notebooks](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.dotnet-interactive-vscode).
* [This repository](https://github.com/aquafir/ACE.BaseMod/archive/refs/heads/master.zip)



## Setup

* Extract the contents of `ACE.BaseMod-master` from this repository.  
* Open `ACE.BaseMod.sln` with Visual Studio

If you use a different directory than `C:\ACE\Server` for your server or want a different mod folder than `C:\ACE\Mods\` you may need to change the template or the settings.  If you use the defaults you can skip these steps.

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
  * Find-ReplaceAll the `HintPath` so mods are referencing your server's assemblys:
    `C:\ACE\Server\`  --> `C:\My\Server\`



<details open><summary>Modify Template</summary>
<video src="https://github.com/aquafir/ACE.BaseMod/assets/83029060/18d2fdd7-cad6-4a91-8402-45b3e332f212"></video>
</details>



Export the `BaseMod` template so it shows up as a new project type in Visual Studio:

* `Project->Export Template->`ACE.BaseMod selected`->Next->Finish`

<details><summary>Export Template</summary>
<video src="https://github.com/aquafir/ACE.BaseMod/assets/83029060/196bfe5e-b54b-4b54-b28a-fc5eb572e6d3"></video>
</details>



## Creating a Mod

* `Ctrl+Shift+N` or `File->New->Project`
* Search for `ACE.BaseMod` (or whatever template you're using)
* `Next->` Name it what you want `->Create`

<details><summary>Create a BaseMod Project</summary>
<video src="https://github.com/aquafir/ACE.BaseMod/assets/83029060/db4b4b2d-3b07-4e2f-b98e-72e83cb9ca19"></video>
</details>

