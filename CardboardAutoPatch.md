The `CardboardAutoPatch` attribute will automatically patch any `BaseUnityPlugin` it is attached to. It is effectively the same as calling CardboardHarmony.PatchInstance() in your Start method.

```cs
// This: 
[CardboardAutoPatch]
[BepInDependency("bingus.cardboard")]
[BepInPlugin("author.mod", "Mod", "1.0.0")]
public class MyPlugin : BaseUnityPlugin
{ 
    // ...
}

// is (effectively) the same as this:
[BepInDependency("bingus.cardboard")]
[BepInPlugin("author.mod", "Mod", "1.0.0")]
public class MyPlugin : BaseUnityPlugin
{ 
    void Start() => CardboardHarmony.PatchInstance(this);

    // ...
}
```