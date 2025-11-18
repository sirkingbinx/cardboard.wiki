ICardboardModdedHandler is an interface for automatically calling methods upon modded events. It does the same thing as CardboardModded but without the need to manage the methods yourself.

Make sure to list Cardboard as a dependency on BepInEx or Cardboard will throw a warning in the log.

## Example
```cs
public class ModdedHandler : ICardboardModdedHandler
{
    /* Three functions and one field are provided. You can see them all below, and you can remove any as they are optional. */
    public void OnModdedJoin()
    {
        Debug.Log("I'm in a modded room");
    }

    public void OnModdedLeave()
    {
        Debug.Log("I left a modded room");
    }

    public void OnPlayerInitialized()
    {
        Debug.Log("The game is done loading (Please do not load AssetBundles here)");
    }

    // You can check if the room is modded on the fly by using the field Modded of ICardboardModdedHandler, as shown here
    public void Example()
    {
        if (Modded)
        {
            // do things
        }
    }
}
```