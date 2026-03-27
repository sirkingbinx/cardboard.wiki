Handles player joining/leaving lobby events.

Make sure to list Cardboard as a dependency on BepInEx or Cardboard will throw a warning in the log.

## Example
```cs
public class LobbyHandler : ICardboardLobbyHandler
{
    //
    public void OnPlayerJoinedRoom(PlayerEventArgs player)
    {
        Debug.Log("person joined room");
    }

    public void OnPlayerLeftRoom(PlayerEventArgs player)
    {
        Debug.Log("person left room");
    }
}
```