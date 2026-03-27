Player-based stuff.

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

### `SystemEnvironment` `Environment`
- **Description**: Represents the current operating system (OS) the player is using.

### `Transform` `LeftHandTransform`
- **Description**: Shorthand operations for `GTPlayer.Instance.LeftHand.controllerTransform`.

### `Transform` `RightHandTransform`
- **Description**: Shorthand operations for `GTPlayer.Instance.RightHand.controllerTransform`.