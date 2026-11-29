# pyspi.calculator.CorrelationFrame

> _<mark style="color:blue;">class</mark>_ **pyspi.calculator.CorrelationFrame**(_<mark style="color:blue;">cf=None, \*\*kwargs</mark>_)

Correlations between SPIs, over pairs of processes, across datasets.&#x20;

A CorrelationFrame holds the SPI-by-SPI Spearman correlations of each dataset (from [`CalculatorFrame.get_correlation_df`](pyspi.calculator.calculatorframe.md)), for comparing how SPIs relate across datasets.

## Example

```python
from pyspi.calculator import CalculatorFrame, CorrelationFrame
from pyspi.data import load_dataset

# compute a calculator frame using your data
calc_frame = CalculatorFrame(
    datasets=[load_dataset("cml"), load_dataset("forex")],
    names=["cml", "forex"],
    config="fabfour",
)
calc_frame.compute()

# create the correlation frame
corr_frame = CorrelationFrame(calc_frame)

# the SPI-by-SPI correlation matrix, averaged over datasets
corr_frame.get_average_correlation()
```

<table><thead><tr><th width="252">Parameters</th><th>Description</th></tr></thead><tbody><tr><td></td><td><ul><li><strong>cf</strong> (<a href="pyspi.calculator.calculator.md">Calculator</a>, <a href="pyspi.calculator.calculatorframe.md">CalculatorFrame</a>, CorrelationFrame <em>or None, optional</em>) - The computed calculators, or a CorrelationFrame to copy in. Default: None.</li><li><strong>kwargs</strong> (<em>optional</em>) - Arguments of <code>CalculatorFrame.get_correlation_df</code>, such as <code>rmmin</code>.</li></ul></td></tr></tbody></table>

> **`__init__`**(_cf=None, \*\*kwargs_)

{% hint style="warning" %}
`get_pvalues()`, `compute_significant_values()` and `get_average_correlation(remove_insig=True)` raise `NotImplementedError`.
The pairs of processes are not independent samples (pairs that share a process are dependent), so no valid p-value can be computed from them this way; use a network-preserving permutation (QAP) analysis instead.
{% endhint %}

## Methods

<table><thead><tr><th width="395">Method</th><th>Description</th></tr></thead><tbody><tr><td><code>merge</code>(other)</td><td>Add the datasets of another CorrelationFrame; datasets must be named.</td></tr><tr><td><code>get_average_correlation</code>(thresh=0.2, absolute=True, summary="mean", remove_insig=False)</td><td>The SPI-by-SPI correlation matrix summarised over datasets (with the pandas reduction named by <code>summary</code>), dropping SPIs with fewer than a fraction <code>thresh</code> of non-NaN entries. <code>remove_insig=True</code> raises <code>NotImplementedError</code>.</td></tr><tr><td><code>get_feature_matrix</code>(sthresh=0.8, dthresh=0.2, dropduplicates=True)</td><td>The SPI-pair-by-dataset correlations, dropping datasets (columns) with fewer than a fraction <code>dthresh</code> of non-NaN entries, then SPI pairs (rows) with fewer than <code>sthresh</code>.</td></tr><tr><td><code>get_pvalues</code>()</td><td><strong>Not available</strong>: raises <code>NotImplementedError</code>.</td></tr><tr><td><code>compute_significant_values</code>()</td><td><strong>Not available</strong>: raises <code>NotImplementedError</code>.</td></tr><tr><td><code>set_sgroups</code>(classes)</td><td>Assign each SPI to the first class (a list of labels) whose labels it carries; an SPI that matches none gets group -1.</td></tr><tr><td><code>set_dgroups</code>(classes)</td><td>Assign each dataset to the first class whose labels it carries.</td></tr><tr><td><code>get_sgroup_ids</code>(names=None), <code>get_sgroup_names</code>(names=None)</td><td>Group indices or names of SPIs, from <code>set_sgroups()</code>.</td></tr><tr><td><code>get_dgroup_ids</code>(names=None), <code>get_dgroup_names</code>(names=None)</td><td>Group indices or names of datasets, from <code>set_dgroups()</code>.</td></tr><tr><td><code>relabel_spis</code>(names, labels)</td><td>Replace the labels of SPIs.</td></tr><tr><td><code>relabel_data</code>(names, labels)</td><td>Replace the labels of datasets.</td></tr></tbody></table>

## Attributes

| Attribute    | Description                                                                         |
| ------------ | ----------------------------------------------------------------------------------- |
| `name`       | Name of the CorrelationFrame object.                                                |
| `mdf`        | The correlations, with a `(Dataset, SPI-1)` row index and `SPI-2` columns.          |
| `ddf`        | The correlations with one row per `(SPI-1, SPI-2)` and one column per dataset.      |
| `shapes`     | `n_processes` and `n_observations` of each dataset.                                 |
| `n_datasets` | Number of datasets.                                                                 |
| `n_spis`     | Number of SPIs.                                                                     |
| `mlabels`    | `{identifier: labels}` of the SPIs.                                                 |
| `dlabels`    | `{dataset name: labels}` of the datasets.                                           |
