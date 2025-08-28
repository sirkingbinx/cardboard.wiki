CardboardHarmony is a decent handler for patching your mod. It is pretty simple to use and only takes a couple arguments.

### `Harmony` `CardboardHarmony.PatchInstance(BepInPlugin)`
- **Description**:
Patches the `BaseUnityPlugin` provided and returns the `Harmony` class used to patch the plugin.

- **Example**:
    ```cs
    using Cardboard.Utils;
    using BepInEx;

    [BepInPlugin("modauthor.modname", "Mod Name", "1.0.0")]
    public class MyMod : BaseUnityPlugin
    {
        Harmony thisHarmony;

        void Start() {
            // Hand it the currently executing BaseUnityPlugin. Check overloads for all the ways you can call PatchInstance.
            thisHarmony = CardboardHarmony.PatchInstance(this);
        }
    }
    ```

- **Overloads**:
    - ``PatchInstance(BepInPlugin _instance)``
    - ``PatchInstance(string _UUID)``

### `void` `CardboardHarmony.UnpatchInstance()`
- **Description**:
    Removes patches for the calling assembly.
- **Example**:
    ```cs
    Harmony thisInstance;

    void OnEnable() => thisInstance = CardboardHarmony.PatchInstance(this);

    // NOTES: OnDisable() is only implemented when using CI/GorillaComputer.
    void OnDisable() => CardboardHarmony.UnpatchInstance();
    ```
- **Overloads**:
    - ``UnpatchInstance(Harmony _instance)``
