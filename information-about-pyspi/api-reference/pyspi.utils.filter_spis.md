---
coverY: 0
---

# pyspi.utils.filter\_spis

## <mark style="color:purple;">**filter\_spis**</mark>(_keywords:_ [_list_](https://docs.python.org/3/library/stdtypes.html#list)_,_ _output\_name:_ [_str_](https://docs.python.org/3/library/stdtypes.html#str) _= None_, _configfile:_ [_str_](https://docs.python.org/3/library/stdtypes.html#str) _= None_)

Write a config of the SPIs that carry every one of the given labels.

Each SPI of the source config is instantiated and kept if its labels (after the config's own labels are merged in) include all `keywords`.
The reduced config is written as `<output_name>.yaml` in the current working directory, and a summary is printed.
Pass the file's path to a [`Calculator`](pyspi.calculator.calculator.md) as `config` to compute the reduced set.

The module codes of the pyspi paper (`M01` to `M14`) are not keywords of the bundled configs.
[Modules of the pyspi paper](https://github.com/DynamicsAndNeuralSystems/pyspi/blob/main/docs/paper_modules.md) lists the SPIs that the paper assigned to each module and shows how to write a config of one module's SPIs.

## Example

```python
from pyspi.utils import filter_spis
from pyspi import Calculator

# using the default source config (the bundled full set): writes linear_spis.yaml
filter_spis(["linear"], "linear_spis")
calc = Calculator(config="linear_spis.yaml")

# using a bundled set, or a user-specified config file, as the source
filter_spis(["linear"], "fast_linear_spis", "fast")
filter_spis(["linear"], "my_linear_spis", "./linear_spis.yaml")

# using a randomly generated name and the default source config
filter_spis(["linear"])
```

## Parameters:

| Parameter     | Type                                                                     | Description                                                                                                                                          |
| ------------- | ------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `keywords`    | [_list_](https://docs.python.org/3/library/stdtypes.html#list) of [_str_](https://docs.python.org/3/library/stdtypes.html#str) | Labels an SPI must all carry, such as `["linear", "undirected"]`. See the [glossary](../spis/glossary-of-terms.md) for the keywords. |
| `output_name` | [_str_](https://docs.python.org/3/library/stdtypes.html#str)_, optional_ | Name of the output file, without `.yaml`, written in the current working directory. Default: None, a random name `config_<hex>`. |
| `configfile`  | [_str_](https://docs.python.org/3/library/stdtypes.html#str)_, optional_ | The source config: the name of a bundled config (such as `"fast"`) or the path of a YAML file. Default: None, the bundled `full` config. |

## Returns

`None` - A new file is created in the current working directory.&#x20;

## Raises:

* **ValueError**: Raised if:
  * `keywords` is empty, is not a list, or contains a keyword that is not a string.
  * `keywords` includes `"unsigned"`, which is not a label (filter by `"strength"` and leave out the SPIs labelled `"signed"` instead).
  * No SPIs match the specified keywords.
  * `configfile` is not the name of a bundled config.
* **FileNotFoundError**: Raised if the `configfile` path cannot be found.
* **OSError**: Raised if there is an error reading the source YAML file.
