| Description | Icon |
| --- | --- |
| A reactive logic component that passes through an invoked input if the [activator](Activator) passes a filter. | <p align="center"><img src="https://github.com/Henry00IS/ReactiveLogic/raw/main/Textures/ReactiveLogicFilter.png" width="128" /></p> |

### Parameters

| Name | Description |
| ---- | ----------- |
| Match Activator Name | The activator name must match this [target name](Target) in order to pass the filter. |

### Inputs

| Name | Description | Parameter |
| ---- | ----------- | --------- |
| Filter | Passes through the input if the activator passes the filter. | `parameter (string)` The parameter to be passed to the output. |

### Outputs

| Name | Description | Parameter |
| ---- | ----------- | --------- |
| Passed | Invoked when the activator passed the filter. | `parameter (string)` The parameter to be passed to the input. |
| Rejected | Invoked when the activator got rejected by the filter. | `parameter (string)` The parameter to be passed to the input. |

### Remarks

The outputs pass through the input parameter when not overridden.