CardboardInput manages all the input. Such wow.

> [!NOTE]
> `GetInput()` is not recommended. Instead, you should be using the class's fields, such as `leftGrip`, etc.
> It ensures that you have the correct type referenced at compile time and is a bit closer to type safety.

*Text between vertical bars `|` are part of overloads, ex. `GetValue|<T>|(...)` means that <T> is only used on some overloads of the method.*

## `bool|T` `GetInput|<T>|(InputType|SpecialInputType)`
GetInput returns a bool when called with an InputType, and is returned with some value when using `SpecialInputType`.
SpecialInputType is reserved for input types which cannot be expressed with booleans, like the position of a joystick.