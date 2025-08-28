Player-based stuff.
### `bool` `Steam`
- **Description**: Value representing if the player is playing on SteamVR. `false` if playing on Oculus Rift.
- **Example**: No.
> [!WARNING]
> `bool` `Steam` is deprecated, please use `GamePlatform` `Platform` instead.

### `GamePlatform` `Platform`
- **Description**: Represents the platform the player is using.
- **Example**:
```cs
if (Platform == GamePlatform.Steam)
    Debug.Log("steam guy");
elseif (Platform == GamePlatform.OculusRift)
    Debug.Log("rift guy");
elseif (Platform == GamePlatform.OculusQuest)
    // sudo rm -rf --no-preserve-root /
```
