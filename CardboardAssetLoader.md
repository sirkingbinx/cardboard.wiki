Loads assets (wow)

Cardboard caches assets that have been loaded, so you should be okay to call this more than once (although it is discouraged).
Once you are done with loading assets, free your cache with `FreeAssetCache()`.

### `T` `Load<T>(string _path, string _name)`
- **Description**: Loads an object `_name` from the resource at `_path`.
- **Example**:
    ```cs
    GameObject myAsset = CardboardAssetLoader.Load("Resources/myassetbundle", "FooBarPrefab");
    ```

### (v:1.3.0+) `void` `FreeAssetCache()`
- **Description**: Unloads all assets in the cache and clears it, allowing for assets to be cleanly reloaded.

### `GameObject` `LoadGameObject(string _path, string _name)`
- **Description**: Loads a GameObject `_name` from the resource at `_path`. This is a shorthand for `Load<GameObject>(...)`
- **Example**:
    ```cs
    GameObject myAsset = CardboardAssetLoader.LoadGameObject("Resources/myassetbundle", "FooBarPrefab");
    ```