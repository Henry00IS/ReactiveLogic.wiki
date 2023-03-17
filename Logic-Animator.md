| Description | Icon |
| --- | --- |
| A reactive logic component that can control a Unity Animator component. | <p align="center"><img src="https://github.com/Henry00IS/ReactiveLogic/raw/main/Textures/ReactiveLogicAnimator.png" width="128" /></p> |

### Parameters

| Name | Description |
| ---- | ----------- |
| Animator | The Unity animation system component. |

### Inputs

| Name | Description | Parameter |
| ---- | ----------- | --------- |
| Play | Plays a state whose name is passed by the string parameter. The name of the parent layer should be included when specifying a state name. For example, if you have a `Bounce` state in the `Base Layer`, the name would be `Base Layer.Bounce`. | `state (string)` The optional (recommended) layer and required name of the state. |
| SetSpeed | Sets the playback speed of the animator to the float parameter. | `speed (float)` The playback speed of the animator; where 1.0 is normal playback. |
| SetParam: | Sets the animator parameter to the given parameter. | `parameter (string)` The parameter that was passed to the input. |

### Outputs

| Name | Description | Parameter |
| ---- | ----------- | --------- |
| None | None        | None      |