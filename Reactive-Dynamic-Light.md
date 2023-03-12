Requires the [Dynamic Lighting](https://github.com/Henry00IS/DynamicLighting) package to be installed.

| Description | Icon |
| --- | --- |
| A reactive logic component that controls a dynamic light source. | None |

### Parameters

| Name | Description |
| ---- | ----------- |
| Light Start Enabled | Whether the light is enabled (full intensity) or disabled (zero intensity) upon scene start. |
| Light Fade In Time | The amount of time in takes in seconds for the light to fade in fully. |
| Light Fade Out Time | The amount of time in takes in seconds for the light to fade out fully. |

### Inputs

| Name | Description | Parameter |
| ---- | ----------- | --------- |
| EnableLight | Enables the dynamic light source. | None |
| DisableLight | Disables the dynamic light source. | None |
| ToggleLight | Toggles the dynamic light source.  | None |

### Outputs

| Name | Description | Parameter |
| ---- | ----------- | --------- |
| None | None        | None      |

### Remarks

It remembers the light intensity as it was upon scene start and fades in or out to that intensity accordingly. Uncheck the `Light Start Enabled` parameter to have zero intensity upon scene start.