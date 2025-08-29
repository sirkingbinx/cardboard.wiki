A util class for creating custom properties and networking information through Photon.

### `void`   `CreateProperty(string key, string value)`
- **Description**: Creates a property using the specified `key` and `value`.
- **Example**:
```cs
void Start() {
    CardboardNetwork.CreateProperty("myModInstalled", "thanks")
}
```

### `Hashtable`  `GetProperties()`
- **Description**: Gets the property `Hashtable` for the local player.
- **Example**:
```cs
Hashtable props = CardboardNetwork.GetProperties();
Hashtable friendProps = CardboardNetwork.GetProperties(myFriendNetPlayer);
```
- **Overloads**:
    - `Hashtable` `GetProperties(NetPlayer)`

### `object`  `GetPlayerProperty(string key)`
- **Description**: Returns the value of the provided key in the player's properties.
- **Example**:
```cs
if (CardboardNetwork.GetPlayerProperty("myModInstalled")) {
    Debug.Log("thanks!");
}
```
- **Overloads**:
    - `object` `GetPlayerProperty(NetPlayer, string)`