# pyspi.calculator.CalculatorFrame

> _<mark style="color:blue;">class</mark>_ **pyspi.calculator.CalculatorFrame**_<mark style="color:blue;">(calculators=None, name=None, datasets=None, names=None, labels=None, \*\*kwargs)</mark>_

A set of Calculators, one per dataset, run and compared together.

### Example

```python
from pyspi.calculator import CalculatorFrame
from pyspi.data import load_dataset

names = ["cml", "forex", "standard_normal"]

# create a calculator frame with one Calculator per dataset
calc_frame = CalculatorFrame(
    name="MyCalculatorFrame",
    datasets=[load_dataset(n) for n in names],
    names=names,
    labels=[["lattice"], ["finance"], ["noise"]],
    config="fabfour",  # passed on to every Calculator
)

# compute every calculator in the frame
calc_frame.compute()

# the results table of the first dataset
calc_frame.calculators[0][0].table

# SPI-by-SPI correlations for each dataset
mdf, shapes = calc_frame.get_correlation_df()
```

***

<table><thead><tr><th width="296">Parameters</th><th>Description</th></tr></thead><tbody><tr><td></td><td><ul><li><strong>calculators</strong> (<a href="pyspi.calculator.calculator.md">Calculator</a>, CalculatorFrame, <em>list or None, optional</em>) - Calculators to start with. Default: None.</li><li><strong>name</strong> (<a href="https://docs.python.org/3/library/stdtypes.html#str"><em>str</em></a><em> or None, optional</em>) - Name of the frame. Default: None.</li><li><strong>datasets</strong> (<em>list or None, optional</em>) - Datasets to build one Calculator each for, all with the same <code>**kwargs</code>. Default: None.</li><li><strong>names</strong> (<em>list or None, optional</em>) - One name per dataset. Default: None (unnamed).</li><li><strong>labels</strong> (<em>list or None, optional</em>) - One list of labels per dataset. Default: None.</li><li><strong>kwargs</strong> (<em>optional</em>) - Arguments of <a href="pyspi.calculator.calculator.md">Calculator</a>, such as <code>config</code>, <code>detrend</code> and <code>zscore</code>, for the Calculators built from <code>datasets</code>. The deprecated <code>subset</code>, <code>configfile</code> and <code>normalise</code> are accepted too, with a <code>DeprecationWarning</code>.</li></ul></td></tr></tbody></table>

> `__init__`(calculators=None, name=None, datasets=None, names=None, labels=None, \*\*kwargs)

## Methods

| Method | Description |
| ------ | ----------- |
| `from_calculator`(calculator) | A CalculatorFrame holding one calculator (a static method). |
| `set_calculator`(calculators) | Replace the calculators of the frame (with a warning if it had any). |
| `add_calculator`(calc) | Add a Calculator, the calculators of another frame, or a DataFrame of calculators. |
| `init_from_list`(datasets, names, labels, \*\*kwargs) | Add one Calculator per dataset, all built with the same Calculator arguments. |
| `init_from_yaml`(document, detrend=False, zscore=None, n\_processes=None, n\_observations=None, normalise=None, \*\*kwargs) | Add one Calculator per dataset listed in a YAML file (each entry with the keys `file`, `dim_order`, `name` and `labels`); a dataset that fails to load is skipped with a warning. `normalise` is the deprecated spelling of `zscore`. |
| `merge`(other) | Add the calculators of another CalculatorFrame. |
| `compute`(\*\*kwargs) | Compute every calculator in the frame, one dataset after another. Takes the arguments of [`Calculator.compute`](pyspi.calculator.calculator.md#compute), so `n_jobs=4` parallelises within each dataset; with `checkpoint_dir=d`, each calculator checkpoints to its own subdirectory `d/0`, `d/1`, ... by its position in the frame. |
| `set_group`(classes) | Call `set_group` on each calculator. |
| `get_correlation_df`(with\_labels=False, \*\*kwargs) | Spearman correlations between SPIs, over pairs of processes, for each dataset. Returns `(mdf, shapes)`, plus the SPI and dataset labels if `with_labels`; `rmmin=True` first shifts each SPI that is not signed to a minimum of 0. An unnamed dataset is named `dataset_<i>` by its position. |

## Attributes

| Attribute | Description |
| --------- | ----------- |
| `name` | The name of the CalculatorFrame. |
| `calculators` | The calculators: a DataFrame with one Calculator per row, in column `0`. |
| `n_calculators` | Number of calculators in the frame. |
| `groups` | The group index of each calculator, as set by `set_group()`. |
