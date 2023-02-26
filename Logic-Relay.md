| Description | Icon |
| --- | --- |
| A reactive logic component that passes through an invoked input. The relay makes it easy to invoke multiple [targets](Target) with a single input. This is very helpful for organization. | <p align="center"><img src="https://github.com/Henry00IS/ReactiveLogic/raw/main/Textures/ReactiveLogicRelay.png" width="128" /></p> |

### Parameters

| Name | Description |
| ---- | ----------- |
| None | None        |

### Inputs

| Name | Description | Parameter |
| ---- | ----------- | --------- |
| Invoke | Invokes the relay passing through the input. | `parameter (string)` The parameter to be passed to the output. |

### Outputs

| Name | Description | Parameter |
| ---- | ----------- | --------- |
| Invoked | Invoked when the relay is invoked. | `parameter (string)` The parameter to be passed to the input. |

### Remarks

The output passes through the input parameter when not overridden.