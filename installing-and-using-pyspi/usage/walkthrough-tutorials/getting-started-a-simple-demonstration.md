---
cover: ../../../.gitbook/assets/fahrul-razi-BR6lrzCPYPk-unsplash.jpg
coverY: 0
---

# Getting Started: A Simple Demonstration

## Simple Demonstration

Now that you have installed _pyspi_, let's get started with a very simple demonstration of how to apply it to a dataset of interest.
Here we generate a dataset of independent Gaussian noise, stored as an `(M, T)` array with one row per process:

{% code fullWidth="false" %}
```python
import numpy as np

rng = np.random.default_rng(42)

M = 5    # 5 processes
T = 500  # 500 observations per process

dataset = rng.standard_normal((M, T))  # our multivariate time series, one row per process
```
{% endcode %}

If your data has one column per process instead (a `(T, M)` array, or a pandas DataFrame with one column per process), pass `dim_order="sp"` to the `Calculator`.
A DataFrame's row or column labels become the process names.
With more processes than observations and no `dim_order`, _pyspi_ warns, since the array may be the wrong way round; pass `dim_order="ps"` to state that the layout is intended.

**Trial run with a reduced set**:

As good practice, we always recommend doing a trial run of _pyspi_ with a smaller set of SPIs first (e.g., the [_fabfour_](../../../information-about-pyspi/spis/spi-subsets.md), [_sonnet_](../../../information-about-pyspi/spis/spi-subsets.md), or [_fast_](../../../information-about-pyspi/spis/spi-subsets.md) sets).
In this way, we can run _pyspi_ on our data quickly, identifying and resolving any potential issues before proceeding with more computationally intensive calculations.
Once you are satisfied with the analysis pipeline, you can scale up to the full _pyspi_ library of 231 SPIs.
Let's do a trial run with the `fast` set by instantiating the `Calculator` object as follows:

```python
from pyspi import Calculator

calc = Calculator(dataset=dataset, config="fast")  # instantiate the calculator object
```

`config` takes the name of a bundled SPI set or the path of your own YAML file (see [SPI Subsets](../../../information-about-pyspi/spis/spi-subsets.md)).
Every argument after `dataset` is keyword-only, so pass `config=`, `zscore=`, `detrend=` and the others by name.

By default, each process (row) of your dataset is **z-scored** along time before SPIs are computed.
To skip this step, pass `zscore=False`; to also remove a linear trend from each process first, pass `detrend=True`.
For more information, see the [API docs](../../../information-about-pyspi/api-reference/pyspi.calculator.calculator.md).

```python
calc_raw = Calculator(dataset=dataset, config="fast", zscore=False)
```

When the Calculator is created, it logs each SPI it initialises and then the pre-processing applied to the data, for verification:

```
Loading configuration file: .../pyspi/configs/fast.yaml
Importing module .statistics.basic
[1] .statistics.basic.Covariance(x,y,{'estimator': 'EmpiricalCovariance'}) -> "cov_EmpiricalCovariance"
...
138 SPI(s) were successfully initialised.
[1/2] Skipping detrending of time series in the dataset.
[2/2] Normalising (z-scoring) each time series in the dataset...
```

Pass `verbose=False` to the `Calculator` to turn this logging off.

{% hint style="info" %}
**Upgrading from pyspi 2.x?**

`subset=`, `configfile=` and `normalise=` still work in pyspi 3, with a `DeprecationWarning`, but `config=` and `zscore=` replace them, and `subset="all"` is now `config="full"`.
The [migration table](https://github.com/DynamicsAndNeuralSystems/pyspi/blob/main/CHANGELOG.md#migrating-from-2x) in the changelog lists every change.
{% endhint %}

Now that we have passed our dataset into the [Calculator](../../../information-about-pyspi/api-reference/pyspi.calculator.calculator.md) object, verified the pre-processing steps, and chosen which SPIs to compute with the `config` parameter, we can compute all of our SPIs by simply calling the compute method:&#x20;

```python
calc.compute()
```

A progress bar is shown while the SPIs are computed, followed by a summary (your timings will differ):

```
SPI Computation Results Summary
============================================================

Total number of SPIs attempted: 138
Number of SPIs computed without error: 138 (100.00%), including 0 not appropriate for this dataset (NaN)
Number of SPIs that failed: 0 (0.00%)
Off-diagonal values: 2760 good
------------------------------------------------------------
Total compute time: 2.81s across 138 timed SPI(s)
Slowest 5:
  dcorr                                               1.96s  ( 69.9%)
  dcoh_multitaper_mean_fs-1_fmin-0_fmax-0-5           0.11s  (  3.8%)
  cds                                                 0.09s  (  3.3%)
  sgc_nonparametric_mean_fs-1_fmin-1e-05_fmax-0-5     0.05s  (  1.9%)
  psi_wavelet_mean_fs-1_fmin-0_fmax-0-5_mean          0.05s  (  1.7%)
------------------------------------------------------------
```

### Accessing the results

Once the calculator has computed each of the statistics, you can access all SPI outputs using the `table` property:

```python
print(calc.table)
```

`calc.table` is a pandas DataFrame with one row per process and a `(spi, process)` column index, so it holds one `M x M` matrix per SPI side by side (here 5 rows and 138 × 5 = 690 columns).
To examine a specific method's outputs, extract its matrix of pairwise interactions ([MPI](../../../information-about-pyspi/spis/glossary-of-terms.md)) using its unique identifier.
For instance, the following code extracts the covariance matrix computed with the maximum likelihood estimator:

```python
print(calc.table["cov_EmpiricalCovariance"])
```

```
process    proc-0    proc-1    proc-2    proc-3    proc-4
proc-0        NaN -0.008746  0.051560 -0.048542  0.057273
proc-1  -0.008746       NaN -0.037210 -0.067392  0.030118
proc-2   0.051560 -0.037210       NaN -0.017160 -0.035675
proc-3  -0.048542 -0.067392 -0.017160       NaN  0.001513
proc-4   0.057273  0.030118 -0.035675  0.001513       NaN
```

In every MPI, the row is the source and the column is the target, so for a directed SPI the entry in row `i` and column `j` measures the influence of process `i` on process `j`.
The diagonal (each process paired with itself) is NaN.

To use the results as features for classification or regression, `calc.feature_vector()` flattens the table to one value per independent pair.
Undirected SPIs store each pair twice (the lower triangle mirrors the upper), and antisymmetric SPIs such as `phase`, `pli`, `wpli`, `psi` and `es_asym` store it twice with the sign flipped.
For these the vector keeps only the pairs `(i, j)` with `i < j`, and a positive antisymmetric value means process `i` leads process `j`.
Directed SPIs keep both orientations.
Self-pairs are dropped unless `include_self=True`.
`pyspi.feature_vector(pyspi.load_table("results.npz"))` does the same for a saved table, using the symmetry traits saved with it.

### Checking the quality of each value

Every value in `calc.table` is either a real, finite number or NaN.
`calc.quality` has the same shape as `calc.table` and gives each cell a code from `pyspi.Quality` saying which: `0` (`Quality.GOOD`) is a finite value, and any other code says why the value is NaN.
The codes, shared with _hctsa_ and _pyhctsa_, are good, error, NaN (undefined or not appropriate, including every self-pair), +/-Inf, and complex.
`calc.quality` is the record of what happened to each cell, and the records below explain its codes.
Here the diagonal cells are coded `2` (`Quality.NAN`) and every other cell is good:

```python
print(calc.quality["cov_EmpiricalCovariance"])
```

```
process  proc-0  proc-1  proc-2  proc-3  proc-4
proc-0        2       0       0       0       0
proc-1        0       2       0       0       0
proc-2        0       0       2       0       0
proc-3        0       0       0       2       0
proc-4        0       0       0       0       2
```

A NaN has one of two causes.
An SPI that is **not appropriate** for the data ran as intended, but the data cannot support its estimate (for example too few observations, tied values for an estimator that needs distinct ones, or a constant series); its reason is in `calc.not_appropriate`, and it is not counted as failed.
An SPI that raised an **error** has its message in `calc.errors`.
For a single pair, the reasons are in `calc.pair_not_appropriate` and `calc.pair_errors`.
An SPI that returns no finite value without raising anything is recorded in `calc.not_appropriate` too.
Both are empty here, and `calc.summary()` gives the counts and identifiers of each:

```python
print(calc.errors)            # {}
print(calc.not_appropriate)   # {}
summary = calc.summary()
print(summary["n_failed"], summary["n_not_appropriate"])  # 0 0
```

For example, the bundled `forex` dataset is quantised: every one of its seven processes contains repeated values (24–212 distinct values across 250 observations).
On it, the five SPIs built on the Kozachenko–Leonenko entropy (which is undefined for tied values) are not appropriate:

```python
from pyspi.data import load_dataset

forex_calc = Calculator(dataset=load_dataset("forex"), config="full")
forex_calc.compute()
print(forex_calc.summary()["not_appropriate"])
```

```
['cce_kozachenko_n-5', 'ce_kozachenko', 'je_kozachenko', 'si_kozachenko_k-1', 'xme_kozachenko_k1']
```

Their values are NaN, with the code `Quality.NAN` in `calc.quality`.
The KSG (`kraskov`) SPIs run, because they break ties with a tiny fixed-seed jitter.

### Saving and loading the results

`calc.save()` writes the results to a file, and `pyspi.load_table()` reads the table back exactly:

```python
import pyspi

calc.save("results.npz")

table = pyspi.load_table("results.npz")
print(table["cov_EmpiricalCovariance"].equals(calc.table["cov_EmpiricalCovariance"]))  # True
```

Results are stored as an `(n_spis, M, M)` array, the data's natural shape, plus the SPI and process names and each SPI's symmetry trait.
The `.npz` file, the canonical format, also stores the quality codes, the errors and not-appropriate reasons, and a record of the run (config, pre-processing, and the pyspi and dependency versions).
`pyspi.load_results("results.npz")` returns all of these, with the quality codes in its `quality` field.
`calc.save("results.csv")` writes the values only, for looking at small results; it cannot be loaded back, and is impractical for the full SPI set.

**Using the full SPI set**:

By default, _pyspi_ instantiates a Calculator with the full set of 231 SPIs.
To use it, create the Calculator either without specifying a config **or** passing `config="full"`:

```python
calc = Calculator(dataset=dataset)  # use all SPIs
# alternatively, name the full set explicitly
calc = Calculator(dataset=dataset, config="full")

# compute the SPIs as usual
calc.compute()
```

While we tried to make the calculator as efficient as possible, computing all statistics can take a while, depending on the size of your dataset.
To give users a sense of how long the full _pyspi_ set takes to run, see the [FAQ](../faq.md) section and the relative costs on the [SPI Subsets](../../../information-about-pyspi/spis/spi-subsets.md) page.

### Using several cores

`calc.compute(n_jobs=...)` computes SPIs in parallel worker processes (`n_jobs=-1` uses every core).
With `checkpoint_dir=...`, each SPI is written to that directory as it finishes, and re-running the same script resumes from the finished SPIs instead of starting again.
On macOS and Windows, the workers start by re-importing your script, so parallel computation must sit inside an `if __name__ == "__main__":` block:

```python
import numpy as np
from pyspi import Calculator

if __name__ == "__main__":
    dataset = np.random.default_rng(42).standard_normal((5, 500))
    calc = Calculator(dataset=dataset, config="fast")
    calc.compute(n_jobs=4, checkpoint_dir="checkpoints")
    calc.save("results.npz")
```

SPIs that share intermediate results run in the same worker, so the speed-up within one dataset is limited.
If you have many datasets, running each one in its own single-core process usually scales better; see [Running at scale](../advanced-usage/distributing-calculations-on-a-cluster.md).

### From the command line

The `pyspi` command computes SPIs on a dataset saved as a `.npy`, `.csv` or `.txt` file (one row per process; add `--dim-order sp` for one column per process) and writes the results table.
For example, after saving the dataset above with `np.save("dataset.npy", dataset)`:

```bash
pyspi compute --data dataset.npy --config fast --output results.npz
```

`python -m pyspi compute` does the same.
Run `pyspi compute --help` for the other options, including `--n-jobs`, `--checkpoint-dir` and `--no-zscore`.

{% hint style="info" %}
**Distributed Computing**&#x20;

Given the intensive nature of calculations with the full SPI set, you might want to explore options for distributed computing, particularly if you are working with large datasets. For further details on how you can get started with running _pyspi_ on a HPC cluster, refer to the [Advanced Usage section](../advanced-usage/distributing-calculations-on-a-cluster.md).&#x20;
{% endhint %}

***

## Bonus: Construct a custom SPI subset

In this simple tutorial, we have demonstrated how you can use reduced sets of SPIs in your analysis.
Sets such as '[fabfour](../../../information-about-pyspi/spis/spi-subsets.md)', '[sonnet](../../../information-about-pyspi/spis/spi-subsets.md)' or '[fast](../../../information-about-pyspi/spis/spi-subsets.md)' offer a streamlined way to ensure your pipeline is working as expected, without overwhelming computational demands.
However, there might be scenarios where these predefined sets don't align with your specific needs or objectives.
In such cases, creating a custom set of SPIs may be highly advantageous.&#x20;

If you would like to construct your own reduced set of SPIs, follow the guide in the [Advanced Usage section](../advanced-usage/creating-a-reduced-spi-set.md) to get started.
We also recommend checking the [table of SPIs](../../../information-about-pyspi/spis/table-of-spis.md) and the [detailed SPI descriptions](../../../information-about-pyspi/spis/spi-descriptions/) to help guide your selection of SPIs when creating your own custom subsets.&#x20;
