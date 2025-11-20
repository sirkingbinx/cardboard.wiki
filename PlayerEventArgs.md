```cs
// The user ID of the player
public string UserId;
    
/// The current nickname of the player
public string NickName;

// The NetPlayer of the player (if they are still in the room)
public NetPlayer? NetUser;

// The VRRig of the player (if they are still in the room)
public VRRig? Rig;

// The Photon realtime player for the user.
public Photon.Realtime.Player PhotonUser;
```