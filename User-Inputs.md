Any invoked input that begins with the name "User" will invoke the output handlers on the target reactive logic component that listen for the same name.

For example invoking `UserExploded` on a target causes the target to invoke the `UserExploded` output.

This bypasses the `IReactive.OnReactiveInput()` method completely and is intended for use by the level designer.

### Examples

The [Logic Group](Logic-Group) component takes advantage of user inputs. The reactive logic components inside of the group can target the [keyword](Target#target-by-keyword) `!group` and invoke a user input on the group. This allows for communication with other logic in the scene.