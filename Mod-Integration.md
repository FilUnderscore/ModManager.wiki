To integrate optional Mod Manager support with your mod.

# Mod Manifest API
To integrate version checking with the Mod Manager mod, create a new `Manifest.xml` file in the same directory as your mod's `ModInfo.xml`. The basic template for a `Manifest.xml` file looks as so. You can also see the [Mod Manager Manifest](https://github.com/FilUnderscore/ModManager/000-ModManager/Manifest.xml) as another example of how to implement the Mod Manifest file.

```xml
<ModManifest>
  <ManifestUrl>https://link-to-remote-mod-folder/Manifest.xml</ManifestUrl> <!-- This is the link to the remote Manifest.xml hosted on another website, for example GitHub.com -->
  <Version>1.0.0</Version> <!-- This is the current mod version to compare the remote mod version against. -->
  <GameVersion ReleaseType="Alpha" Major="20" Minor="5" Build="2" /> <!-- This represents the following: Alpha 20.5 (b2) -->
</ModManifest>
```

# Mod Manager API
Create a new class in your mod's C# project called `ModManagerAPI.cs` and paste the code from the original [Mod Manager API class definition](https://github.com/FilUnderscore/ModManager/blob/dev/API/ModManagerAPI.cs). This class may periodically update over time so keep your eyes out for patch notes which will mention if your API class needs to be updated.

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
### Creating a Mod Setting
To create a mod setting with your new `ModManagerAPI.ModSettings` instance, ensure you have a variable you want to store/load your setting from, then call `ModSettings.Hook<T>(string key, string nameUnlocalized, Action<T> setCallback, Func<T> getCallback, Func<T, (string unformatted, string formatted)> toString, Func<string, (T result, bool success)> fromString);` with your new `ModSettings` instance.

```cs
// Define your variable at the beginning of the class.
private int test123 = 0; // Note: This value will be the default setting when reset.

modSettings.Hook(
    "test123",                                     // This is the Mod Setting key. This must always be unique for all settings for the mod.
    "xuiModSettingTest123",                        // This is the localization key for the setting's label. The value is fetched from the Localization.txt file in your mod's Config folder.
    value => this.test123 = value,                 // This is the value setter, it updates the value of the variable we have hooked onto.
    () => this.test123,                            // This is the value getter, it gets the value of the variable we have hooked onto.
    toStr => (toStr.ToString(), toStr.ToString()), // This is the string representation of the currently applied setting.
    str =>                                         // This is the converter from the String representation of the setting, back to the variable type of the setting.
{
    bool success = int.TryParse(str, out int val); // Attempt to convert the input to an integer. 
                                                   // If success is true, the input will be accepted.
                                                   // If success is false, the input will be rejected, and the text will change to red to indicate
                                                   // to the user that an invalid input has been entered and will not be saved.
    return (val, success);
});
```
# Design Choices
The API was designed as a wrapper instead of a DLL because one of the features of the API is that the Mod Manager mod should be optional for the end-user, hence it provides an optional way to interface with the Mod Manager mod should the user choose to use it.

The downside to this approach however, is that each implementation of the API will therefore need to be updated every time the main API is updated, hence the Mod Manager runs on [Semantic Versioning](https://semver.org/) to try ensure minimal breakage and clear communication between users and Mod Developers. Hence, the API of `1.0.0` may not be compatible with `2.0.0` in some cases, and so on. However the API of `1.0.0` should be compatible with `1.1.0`, `1.1.1`, etc.