```cs
// The room code of the room.
public string Code;

// Represents if the room is modded.
public bool IsModded;

// Represents if the room is a private room.
public bool IsPrivate;

// The gamemode string of the room.
public string GamemodeString;

// An array of all players in the lobby (including the Local Player)
public NetPlayer[] Players;

// The current master client of the room.
public NetPlayer MasterClient;
```