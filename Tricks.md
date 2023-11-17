### Nuget Packages

To export a used package to the Mod folder add (or enable) `CopyLocalLockFileAssemblies` in the mod's .csproj:

```
	<PropertyGroup>
        ...
		<CopyLocalLockFileAssemblies>true</CopyLocalLockFileAssemblies>
	</PropertyGroup>
```

### Publicizer

To get access to inaccessible members of ACE add the [Krafs.Publicizer](https://github.com/krafs/Publicizer) [Nuget package](https://www.nuget.org/packages/Krafs.Publicizer).  Then add something like this to the mod's .csproj:

```
	<PropertyGroup>
		<PublicizeAll>true</PublicizeAll>
	</PropertyGroup>
```

### Categories

To selectively patch methods use `Harmony.PatchCategory(categoryName)` on startup:

```csharp
        if (Settings.EnableOnAttackForNonAetheria)
            Mod.Harmony.PatchCategory(Settings.OnAttackCategory);
```


Nothing should be needed when shutting down.
