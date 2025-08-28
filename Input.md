## Input
Handles controller inputs.
### `enum`  `InputType`
- leftPrimary
- leftSecondary
- leftGrip
- leftTrigger
- leftStick

- rightPrimary
- rightSecondary
- rightGrip
- rightTrigger
- rightStick

### `bool`  `Input.GetValue(InputType _inputType)`
- **Description**: Gathers the value of the `_inputType`.
- **Example**:
    ```cs
    void Update()
    {
        if (Input.GetValue(InputType.rightPrimary))
        {
            // stuff to do when the right primary is pressed
            // you couldn't have figured out how to use GetValue() without me
            // thank me for my services by starring the CardboardLib repository
        }
    }
    ```
