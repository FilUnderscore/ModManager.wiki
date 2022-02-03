To integrate optional Mod Manager support with your mod.

# Mod Manager API
Create a new class in your mod's C# project called `ModManagerAPI.cs` and paste the code from the original [Mod Manager API class definition](https://github.com/FilUnderscore/ModManager/blob/dev/Source/API/ModManagerAPI.cs). This class may periodically update over time so keep your eyes out for patch notes which will mention if your API class needs to be updated.

The Mod Manager API has been built so that it can be seamlessly integrated into your projects without causing any errors during development for both you and your end-users (the players running your mod can still use it without the Mod Manager installed without any errors).

Before you begin using the Mod Manager API wrappers provided in the `ModManagerAPI.cs` file you have now created, you must always wrap any Mod Manager API function calls in the following if-statements.
```cs
if(ModManagerAPI.IsModManagerLoaded())
{
}
```
Failure to do so will result in warnings being reported to both you and the end-user when running the mod, which will not prevent use of the mod but serve as a warning that Mod Manager API calls will be ignored due to no Mod Manager being detected.

## Mod Settings
Mod Settings allow you to store persistent settings for your mod by hooking directly into field values and setting up the settings page that the end-user will see and interact with automatically. Mod Settings only work when the Mod Manager API has detected an instance of the Mod Manager DLL loaded into the current process.

To begin integrating Mod Settings into your mod, create a new instance of the `ModManagerAPI.ModSettings` wrapper in your mod's `IModApi` extended class.

```cs
using CustomModManager.API;

// Class definition here

public void InitMod(Mod _modInstance)
{
    if(ModManagerAPI.IsModManagerLoaded())
    {
         ModManagerAPI.ModSettings settings = ModManagerAPI.GetModSettings(_modInstance);
    }
}
```