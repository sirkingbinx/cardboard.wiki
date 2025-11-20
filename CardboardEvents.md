CardboardEvents is a collection of events based on [a simular class in HoneyLib](https://github.com/BzzzThe18th/HoneyLib/blob/main/Events/Events.cs). It includes actions for joining/leaving rooms, player-based events and initialization.

## Actions
- `OnJoinedRoom(RoomEventArgs)`: Called when the local player joins a room.
- `OnLeftRoom()`: Called when the local player leaves a room.
- `OnPlayerJoinedRoom(PlayerEventArgs)`: Called when a player joins the current room.
- `OnPlayerLeftRoom(PlayerEventArgs)`: Called when a player leaves the current room.
- `OnMasterClientChanged(PlayerEventArgs)`: Called when the master client changes in the current room.
- `OnPlayerSpawned()`: Called when the local player completes loading. (alias of `GorillaTagger.OnPlayerSpawned`)

## Usage
```cs
void Start() => CardboardEvents.OnPlayerSpawned += OnPlayerSpawned; // subscribe to the event

void OnPlayerSpawned() {
    Debug.Log("yay");
}
```
```cs
void Start() => CardboardEvents.OnJoinedRoom += OnJoinedRoom; // subscribe to the event

void OnJoinedRoom(RoomEventArgs args) {
    Debug.Log($"{args.Code}"); // room code
}
```