### IReactive Interface

You can make any existing `MonoBehaviour` in your project reactive by implementing the `IReactive` interface:

```CSharp
public class Button : MonoBehaviour, IReactive
{
   ...
}
```

### IReactive Implementation

The `IReactive` interface and system require a common implementation, you should copy this into your class:

```CSharp
#region Required IReactive Implementation

[SerializeField]
private ReactiveEditor _reactiveEditor;

[SerializeField]
[HideInInspector]
private List<ReactiveOutput> _reactiveOutputs = new List<ReactiveOutput>();
public List<ReactiveOutput> reactiveOutputs => _reactiveOutputs;

public ReactiveMetadata reactiveMetadata => _reactiveMeta;

#endregion Required IReactive Implementation

private static ReactiveMetadata _reactiveMeta = new ReactiveMetadata();
```

Only the last line should be modified to provide [metadata](#ireactive-metadata).

### IReactive Metadata

This contains a list of inputs, outputs, parameters and descriptions among other things.

This is primarily used to support the game developer within Unity Editor and is not a requirement for function.

The last line in the code above could for example be:

```CSharp
private static ReactiveMetadata _reactiveMeta = new ReactiveMetadata(
    new MetaInterface(MetaInterfaceType.Input, "Use", "When a player presses the button."),
    new MetaInterface(MetaInterfaceType.Output, "Pressed", "Invoked when the button has been pressed."),
    new MetaInterface(MetaInterfaceType.Output, "Reset", "Invoked when the button is reset after being pressed.")
);
```

This declares an input "Use" with a description. The player could for example press the `E`-Key and invoke the "Use" input on the button. Then the output "Pressed" will be invoked when the button is down and "Reset" will be invoked when the button is up. These inputs and outputs will appear in the Unity Editor to help make clever suggestions and prevent typos.

You will find more `MetaInterface`-constructor overloads to provide details for a parameter name, type and description.

For example:

```CSharp
new MetaInterface(MetaInterfaceType.Input, "Message", "Logs a message to the Unity Console.",
                  "message", MetaParameterType.String, "The message to be logged in the console.")
```

### Handling Inputs

The `IReactive` interface requires a function to be implemented that handles inputs:

```CSharp
public void OnReactiveInput(ReactiveInput input)
{
    switch (input.name)
    {
        case "Use":
            
            ...
            
            break;
    }
}
```

Here you can write custom logic for the input name that was invoked. The `input` class contains useful details such as the [activator](Activator), [caller](Caller) and parameter passed to the input.

### Handling Outputs

The `IReactive` interface provides extension methods on your current `MonoBehaviour`. You can find them by prefixing the call with `this`.

```CSharp
this.OnReactiveOutput(input.activator, "Pressed");
```

This invokes all user-configured output handlers on this component matching the specified output name, "Pressed" in this case.

If you wish to pass along a parameter you can do so with this variant of the function:

```CSharp
this.OnReactiveOutput(input.activator, "Pressed", parameter);
```

Where `parameter` is an `object` that can be of various parameter types.