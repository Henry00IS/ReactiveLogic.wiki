| Description | Icon |
| --- | --- |
| A reactive logic component that executes a Unity event when invoked. This makes it easy to communicate with a component that is not reactive. | <p align="center"><img src="https://github.com/Henry00IS/ReactiveLogic/raw/main/Textures/ReactiveLogicUnity.png" width="128" /></p> |

### Parameters

| Name | Description |
| ---- | ----------- |
| Parameter Mode | The parameter type expected to pass to the Unity event. |

### Inputs

| Name | Description | Parameter |
| ---- | ----------- | --------- |
| Invoke | Invokes the Unity event. | `parameter (string)` The parameter to be passed to the Unity event. |

### Outputs

| Name | Description | Parameter |
| ---- | ----------- | --------- |
| None | None        | None      |

### Remarks

This component encourages visual programming, which is a bad idea. You essentially have code in the scene that tinkers around in C# and can cause serious bugs that are hard to trace and fix months from now. Use this component sparingly!