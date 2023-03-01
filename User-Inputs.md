Any invoked input that begins with the name "User" will invoke the output handlers on the target reactive logic component that listen for the same name.

For example invoking `UserExploded` on a target causes the target to invoke the `UserExploded` output.

This bypasses the `IReactive.OnReactiveInput()` method completely and is intended for use by the level designer.