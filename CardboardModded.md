## CardboardModded
- **Description**:
A class providing modded functionality from most Utilla forks. If Utilla is not installed, Cardboard will manage the modded room functionality itself.
To use it, subscribe a modded join function to delegates `ModdedJoin` and `ModdedLeave`.
- **Example**:
    ```cs
    using Cardboard.Classes;
    using BepInEx;

    public class MyGamemodeHandler : MonoBehaviour
    {
        /*
        CardboardModded now provides a variable for checking if the lobby is modded.
        :: CardboardModded.IsModded

        bool inModded = false;

        public void ModdedJoin() => inModded = true;
        public void ModdedLeave() => inModded = false;

        public void Start()
        {
            CardboardModded.ModdedJoin += ModdedJoin
            CardboardModded.ModdedLeave += ModdedLeave
        }
        */

        public void Update()
        {
            if (CardboardModded.IsModded)
            {
                // Do your modded stuff here
            }
        }
    }
    ```

### `bool` `IsModded`
- **Description**:
Represents if the current lobby is a modded lobby.

### `Action` `ModdedJoin`
- **Description**:
All delegates of `ModdedJoin` are called when the player joins a modded lobby.

### `Action` `ModdedLeave`
- **Description**:
All delegates of `ModdedLeave` are called when the player leaves a modded lobby.
