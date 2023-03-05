| Description | Icon |
| --- | --- |
| A reactive logic component that groups together multiple reactive logic components. The grouped reactive logic components target only each other and not global names outside of the group. | <p align="center"><img src="https://github.com/Henry00IS/ReactiveLogic/raw/main/Textures/ReactiveLogicGroup.png" width="128" /></p> |

### Parameters

| Name | Description |
| ---- | ----------- |
| None | None        |

### Inputs

| Name | Description | Parameter |
| ---- | ----------- | --------- |
| None | None        | None      |

### Outputs

| Name | Description | Parameter |
| ---- | ----------- | --------- |
| None | None        | None      |

### Remarks

This component is special and well suited for prefabs. The logic inside the group cannot be targeted by name from outside sources, and vice versa, the logic inside the group cannot be targeted by name from outside sources. Anything parented below the group forms a closed system.

#### Group Outputs

The reactive logic components inside of the group can target the [keyword](Target#target-by-keyword) `!group` and invoke a [user input](User-Inputs) on the group. This allows for communication with other logic in the scene.