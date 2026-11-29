# pyspi.data.Data

> _<mark style="color:blue;">class</mark>_  **pyspi.data.Data**<mark style="color:blue;">(</mark>_<mark style="color:blue;">data=None, dim\_order=None, detrend=False, zscore=None, name=None, procnames=None, n\_processes=None, n\_observations=None, normalise=None</mark>_<mark style="color:blue;">)</mark>

**A multivariate time series: processes x observations x replications.**

Data holds `M` processes of `T` observations (and `R` replications, usually 1) as a read-only array, each process optionally detrended and z-scored along time.
The order of the dimensions of the array you provide is given by `dim_order`, one character per dimension: `'p'` for processes, `'s'` for observations (samples) and `'r'` for replications.
So `'ps'` reads an `(M, T)` array with one row per process, and `'sp'` reads a `(T, M)` array or a DataFrame with one column per process.

Data copies its input.
A series with a non-finite value (NaN or Inf) is refused with a `ValueError`, and so is a constant process (one with no variation, or, with `detrend=True`, one that is exactly linear), since no pairwise statistic is defined for it.
Statistics cache intermediate results on the instance, and changing the series with `set_data`, `add_process` or `remove_process` drops every cache.

### Example

```python
import numpy as np
from pyspi.data import Data, load_dataset

# 3 processes of 1000 observations
data = Data(np.random.randn(3, 1000), dim_order="ps")

# a bundled example dataset, as a Data object
data_forex = load_dataset("forex")

# replace the series in an existing object: here 4 processes, one per column
data.set_data(np.random.randn(1000, 4), dim_order="sp")
print(data.to_numpy(squeeze=True).shape)  # (4, 1000)
```

***

<table><thead><tr><th width="190">Parameters:</th><th>Description</th></tr></thead><tbody><tr><td></td><td><ul><li><strong>data</strong> (<em>array_like, str or None, optional</em>) – The time series: a numpy array, a pandas DataFrame, or the path of a <code>.npy</code>, <code>.txt</code>, <code>.csv</code> or <code>.ts</code> file (<code>.ts</code> needs the <code>tsfile</code> extra). Default: None, an empty Data to fill with <code>add_process</code>.</li><li><strong>dim_order</strong> (<a href="https://docs.python.org/3/library/stdtypes.html#str"><em>str</em></a><em> or None, optional</em>) – The order of the dimensions of <code>data</code>, as above. None reads <code>'ps'</code> and warns when that gives more processes than observations, which often means the other order was meant; a <code>dim_order</code> passed explicitly never warns. Default: None.</li><li><strong>detrend</strong> (<a href="https://docs.python.org/3/library/functions.html#bool"><em>bool</em></a><em>, optional</em>) - Remove the least-squares line from each process. Default: False.</li><li><strong>zscore</strong> (<a href="https://docs.python.org/3/library/functions.html#bool"><em>bool</em></a><em> or None, optional</em>) – z-score each process along time (<code>ddof=1</code>), per process rather than over the whole dataset. Default: None, which means True.</li><li><strong>name</strong> (<a href="https://docs.python.org/3/library/stdtypes.html#str"><em>str</em></a><em> or None, optional</em>) – Name of the dataset. Default: None.</li><li><strong>procnames</strong> (<a href="https://docs.python.org/3/library/stdtypes.html#list"><em>list</em></a><em> or None, optional</em>) – One unique name per process, converted to strings. Default: None, which takes the names of a DataFrame's processes (its index under <code>'ps'</code>, its columns under <code>'sp'</code>, unless they are a <code>RangeIndex</code>) and otherwise gives <code>proc-0</code>, <code>proc-1</code>, ...</li><li><strong>n_processes</strong> (<a href="https://docs.python.org/3/library/functions.html#int"><em>int</em></a><em> or None, optional</em>) – Keep only the first <code>n_processes</code> processes. Default: None (all).</li><li><strong>n_observations</strong> (<a href="https://docs.python.org/3/library/functions.html#int"><em>int</em></a><em> or None, optional</em>) – Keep only the first <code>n_observations</code> observations. Default: None (all).</li><li><strong>normalise</strong> (<em>optional</em>) – <strong>Deprecated</strong> spelling of <code>zscore</code>, to be removed in pyspi 4.0; emits a <code>DeprecationWarning</code>. Default: None.</li></ul></td></tr></tbody></table>

> `__init__`(_data=None_, _dim\_order=None_, _detrend=False,_ _zscore=None_, _name=None_, _procnames=None_, _n\_processes=None_, _n\_observations=None_, _normalise=None_)

## Methods

| Method | Description |
| ------ | ----------- |
| `set_data`(data\[, dim\_order, name, n\_processes, n\_observations, verbose]) | Replace the series held by this instance. The new series is checked and pre-processed with this instance's `detrend` and `zscore` settings, and every statistic cache is dropped. |
| `add_process`(proc\[, verbose]) | Append one process (a 1-D array with as many observations as the dataset), pre-processed as the others were. |
| `remove_process`(procs) | Remove the processes with the given index or indices. |
| `to_numpy`(\[realisation, squeeze]) | The series as a read-only numpy array of shape `(M, T, R)`, or `(M, T)` for one `realisation`, less any length-1 dimensions when `squeeze`. Copy it to modify it. |
| `convert_to_numpy`(data) | Read an array, a DataFrame or a file path into a numpy array (a static method). |

## Attributes

| Attribute        | Description                                     |
| ---------------- | ----------------------------------------------- |
| `name`           | Name of the data object.                        |
| `procnames`      | List of process names.                          |
| `n_processes`    | Number of processes, `M`.                       |
| `n_observations` | Number of observations per process, `T`.        |
| `n_replications` | Number of replications, `R`.                    |
| `zscore`         | Whether each process is z-scored.               |
| `detrend`        | Whether each process is detrended.              |

## Bundled datasets

The `pyspi.data` module also provides three example datasets:

| Function | Description |
| -------- | ----------- |
| `load_dataset`(name) | Load a bundled example dataset as a z-scored `Data`: `'forex'` (foreign-exchange rates, 7 processes of 250 observations), `'cml'` (a coupled map lattice, 10 processes of 500 observations) or `'standard_normal'` (independent standard normal noise, 5 processes of 200 observations). |
| `available_datasets`() | `{name: description}` for every dataset `load_dataset` takes. |
