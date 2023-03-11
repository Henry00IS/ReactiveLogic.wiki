| Description | Icon |
| --- | --- |
| A reactive logic component that matches the input parameter to a list of cases and invokes the associated output. | <p align="center"><img src="https://github.com/Henry00IS/ReactiveLogic/raw/main/Textures/ReactiveLogicCase.png" width="128" /></p> |

### Parameters

| Name | Description |
| ---- | ----------- |
| Cases | The list of cases each with Value to be matched and the Name of the output. The Name will be invoked as Case[Name] when the input parameter matches the Value. |

### Inputs

| Name | Description | Parameter |
| ---- | ----------- | --------- |
| Invoke | Invokes a case output matching the string parameter. | `parameter (string)` The parameter value to match against the case values. |

### Outputs

| Name | Description | Parameter |
| ---- | ----------- | --------- |
| Case[Name] | Invoked when the input parameter matched a certain case. | `parameter (string)` The parameter that was passed to the input. |
| Default | Invoked when no case output matched the input parameter. | `parameter (string)` The parameter that was passed to the input. |

### Remarks

The outputs pass through the input parameter when not overridden.