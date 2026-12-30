---
description: Description of all pre-defined subsets in pyspi.
coverY: 0
---

# SPI Subsets

_pyspi_ bundles eight SPI sets that can be used directly when instantiating a [`Calculator`](../api-reference/pyspi.calculator.calculator.md), by passing the set's name as `config`.
Below we provide details about each set, including its intended purpose and its approximate cost relative to `full`, measured on one core with _M_ = 16 processes of _T_ = 1000 observations.
Costs grow steeply with both _M_ and _T_, so treat these figures as a guide to the relative cost of the sets rather than as run times.

<table><thead><tr><th width="186">Set</th><th width="100"># of SPIs</th><th width="110">Cost vs. full</th><th>Description</th></tr></thead><tbody><tr><td><code>full</code></td><td><code>244</code></td><td>100%</td><td><strong>Default</strong> option. Every bundled SPI.</td></tr><tr><td><code>fast</code></td><td><code>138</code></td><td>~3%</td><td>All but the slowest SPIs. A good balance between comprehensiveness and computational demand for general use.</td></tr><tr><td><code>benchmarked_p99</code></td><td><code>229</code></td><td>~45%</td><td>Everything in the <code>full</code> of <em>pyspi</em> 3.0 except <code>bary_softdtw_corr</code> and <code>gpfit_RBF</code>, which together cost more than the other 229 SPIs.</td></tr><tr><td><code>benchmarked_p95</code></td><td><code>213</code></td><td>~8%</td><td><code>benchmarked_p90</code> plus costlier settings of its methods (<code>ccm_E-10</code>, <code>dcorrx_maxlag-10</code>, <code>cce_kozachenko</code>, Itakura soft-DTW).</td></tr><tr><td><code>benchmarked_p90</code></td><td><code>207</code></td><td>~5%</td><td>For large batches of datasets.</td></tr><tr><td><code>benchmarked_p80</code></td><td><code>185</code></td><td>~2%</td><td>For cost-constrained sweeps.</td></tr><tr><td><code>sonnet</code></td><td><code>14</code></td><td>~4%</td><td>One representative SPI for each of the 14 modules found by clustering SPIs according to their empirical behaviour on over 1000 MTS, as described in this <a href="https://www.nature.com/articles/s43588-023-00519-x">paper</a>. Two of the representatives were replaced in <em>pyspi</em> 3.0, because the originals are no longer bundled. The SPIs that the paper assigned to each module are listed in <a href="https://github.com/DynamicsAndNeuralSystems/pyspi/blob/main/docs/paper_modules.md">Modules of the pyspi paper</a>.</td></tr><tr><td><code>fabfour</code></td><td><code>4</code></td><td>&#x3C;0.1%</td><td>Four basic pairwise measures that are commonly used in the literature: covariance, Spearman's correlation, directed information and power-envelope correlation. Ideal for smoke tests and quick sanity checks.</td></tr></tbody></table>

Each `benchmarked_p<N>` set holds about the cheapest _N_% of the 231 SPIs in the `full` of _pyspi_ 3.0, ranked by amortized cost (SPIs that share a cache split its cost) on one core at _M_ = 16, _T_ = 1000, with cache groups kept whole.
The 13 SPIs added to `full` since then are in no other bundled set.
A few SPIs are placed by hand, and the header of each config file lists them:

* An SPI that the ranking puts in `benchmarked_p90` or `benchmarked_p95` (but not `benchmarked_p80`) and whose cost grows about as _T_² or faster moves to the next larger set, except `anm` and `hsic`, which stay in `benchmarked_p90` since no other SPI tracks them closely.
  The rule does not reach `benchmarked_p80`, which keeps `dtw`, `dtw_constraint-itakura` and `lcss_constraint-itakura` although their cost grows as fast.
* An SPI that a cheaper SPI tracks closely goes to `benchmarked_p99`.
* `cds` and `te_kraskov_NN-4_DCE-AUTO_k-2_kt-1_l-1_lt-1` are in `benchmarked_p90` for coverage although they cost more than its cutoff.

The [benchmark README](https://github.com/DynamicsAndNeuralSystems/pyspi/blob/main/bench/README.md) describes how the costs were measured, and its [report](https://github.com/DynamicsAndNeuralSystems/pyspi/blob/main/bench/results/analysis/report.md) shows how cost scales with _M_ and _T_.

<details>

<summary>The SPIs in <code>fabfour</code> and <code>sonnet</code></summary>

`fabfour`: `cov_EmpiricalCovariance`, `spearmanr`, `di_gaussian_n-5`, `pec`.

`sonnet`: `cov_EmpiricalCovariance`, `dtw_constraint-itakura`, `bary_dtw_corr`, `anm`, `di_gaussian_n-5`, `te_kraskov_NN-4_DCE-AUTO_MAX-CORR-AIS_k-max-10_tau-max-4`, `phi_star_t-1_norm-0`, `cohmag_multitaper_mean_fs-1_fmin-0_fmax-0-5`, `psi_multitaper_mean_fs-1_fmin-0_fmax-0-5`, `pli_multitaper_mean_fs-1_fmin-0_fmax-0-5`, `sgc_nonparametric_mean_fs-1_fmin-1e-05_fmax-0-5`, `psi_wavelet_mean_fs-1_fmin-0_fmax-0-5_mean`, `coint_aeg_tstat_trend-ct_autolag-aic_maxlag-10`, `pec`.

The [table of SPIs](table-of-spis.md) describes the SPIs.

</details>

### Subset Usage

To use a set, initialise the [`Calculator`](../api-reference/pyspi.calculator.calculator.md) with its name as `config`:

```python
from pyspi import Calculator
import numpy as np

dat = np.random.randn(2, 100)
calc = Calculator(dataset=dat, config="fast")
calc.compute()
```

Leaving out `config` uses `full`.
The same names work on the command line, as in `pyspi compute --data dat.npy --config fast`.

### Custom sets

`config` also accepts the path of your own YAML file, in the same format as the bundled ones:

```python
calc = Calculator(dataset=dat, config="myconfig.yaml")
```

[Creating a reduced SPI set](../../installing-and-using-pyspi/usage/advanced-usage/creating-a-reduced-spi-set.md) shows how to write one by hand or filter one by keyword with `pyspi.utils.filter_spis`.
A custom config is not limited to the SPIs in `full`: nearly all of the SPIs removed from `full` in pyspi 3.0, and other statistics that are available by name but not bundled, can still be computed by listing them in a custom config.
The changelog's [SPI set changes](https://github.com/DynamicsAndNeuralSystems/pyspi/blob/main/CHANGELOG.md#spi-set-changes) list which SPIs were removed from `full` and why.
