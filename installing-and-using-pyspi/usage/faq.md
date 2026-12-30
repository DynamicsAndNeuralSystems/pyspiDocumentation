---
description: >-
  These FAQs aim to cover the basic questions new users might have when using
  pyspi.
---

# FAQ

> ### _How many SPIs should I measure for my dataset?_

When starting out, we recommend that users work with a smaller subset of available SPIs first, so they get a sense of computation times and working with the output in a lower-dimensional space. Users have the option to pass in a customised configuration _.yaml_ file as described in the [creating a reduced SPI set documentation. ](advanced-usage/creating-a-reduced-spi-set.md)

Alternatively, _pyspi_ bundles several pre-defined [SPI sets](../../information-about-pyspi/spis/spi-subsets.md) that can serve as good starting points.
The _sonnet_ set includes 14 SPIs selected to represent the modules identified through hierarchical clustering in the [original paper](https://doi.org/10.1038/s43588-023-00519-x) ([free to read](https://rdcu.be/dn3JB), [arXiv preprint](https://arxiv.org/abs/2201.11941)).
The SPIs that the paper assigned to each module are listed in [Modules of the pyspi paper](https://github.com/DynamicsAndNeuralSystems/pyspi/blob/main/docs/paper_modules.md).
To retain as many SPIs as possible while minimising computation time, the _fast_ set omits the most computationally expensive SPIs, and the _benchmarked\_p80_ to _benchmarked\_p99_ sets keep about the cheapest 80–99% of the full set.
Choose a set with the `config` argument of the [_Calculator_](../../information-about-pyspi/api-reference/pyspi.calculator.calculator.md):

```python
import numpy as np
from pyspi import Calculator

data = np.random.randn(5, 500)  # your dataset, one row per process
calc = Calculator(dataset=data, config="sonnet")  # or config="fast"
```

***

> ### _What pre-processing steps are applied to my data?_&#x20;

There are two pre-processing steps that can be applied to your raw multivariate time series (MTS) dataset before computing SPIs:&#x20;

(1) **Detrend:** Remove the least-squares line from each time series in the dataset individually along the time dimension, using the [SciPy detrend function](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.detrend.html) with default settings.
If enabled, detrending is always applied to the dataset **before z-scoring.**&#x20;

(2) **Z-score:** Z-score each time series in the dataset individually along the time dimension, using the [SciPy zscore function](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.zscore.html) with `ddof=1`.&#x20;

By **default**, when instantiating a [`Calculator()`](../../information-about-pyspi/api-reference/pyspi.calculator.calculator.md) object with your dataset, _pyspi_ z-scores each time series (each process of the MTS dataset) individually along the time axis, and does not detrend.
Because each process is z-scored separately, one process never influences the values of another.

If you would to specify which pre-processing steps to include/exclude, you can pass the corresponding flags for each operation when instantiating a [`Calculator()`](../../information-about-pyspi/api-reference/pyspi.calculator.calculator.md). Here are some examples of how you can skip either or both operations:

```python
# skip detrending, keep z-scoring
calc = Calculator(dataset=data, detrend=False)

# skip z-scoring, keep detrending
calc = Calculator(dataset=data, zscore=False, detrend=True)

# disable both detrending and zscoring
calc = Calculator(dataset=data, zscore=False, detrend=False)
```

After successfully instantiating a Calculator object, a summary of the pre-processing steps will be displayed for verification before computing SPIs.
Here is an example of the output with the `fast` set and the default settings (no detrending, z-scoring):

```
138 SPI(s) were successfully initialised.
[1/2] Skipping detrending of time series in the dataset.
[2/2] Normalising (z-scoring) each time series in the dataset...
```

A process with no variation (or, with `detrend=True`, one that is exactly linear) cannot be paired meaningfully with any other, so the Calculator refuses it with a `ValueError` naming it; remove such processes first.

> ### _How long does pyspi take to run?_

This depends on the size of your multivariate time series (MTS) data – both the number of processes and the number of time points (observations). In general, we recommend that users try running _pyspi_ first with a small representative sample from their dataset to assess time and computing requirements, and scaling up accordingly. The amount of time also depends on the feature set you’re using – whether it’s the full set of all SPIs or a reduced set (like _sonnet_ or _fast_ described above).

As a rough guide, on a single laptop core the _fast_ set takes a few seconds on 5 processes of 500 observations, and the full set takes about half a minute on the 7 processes of 250 observations in the bundled `forex` dataset.
Cost grows steeply with both the number of processes and the length of the series, so expect much longer run times for larger datasets.
The [SPI Subsets](../../information-about-pyspi/spis/spi-subsets.md) page gives the approximate cost of each bundled set relative to the full set, and the [benchmark report](https://github.com/DynamicsAndNeuralSystems/pyspi/blob/main/bench/results/analysis/report.md) in the _pyspi_ repository shows how cost scales across a grid of 4 to 64 processes and 200 to 3200 observations.
After a run, `calc.timings` gives the time taken by each SPI, and `calc.summary()` lists the slowest.

***

> ### _How can I contribute to pyspi?_

Contributions play a vital role in the continual development and enhancement of pyspi, a project built and enriched through community collaboration. By participating in this project, you are contributing to the broader community and helping shape the future of this package.

Code is not the only way to contribute to _pyspi_. Reviewing pull requests, answering questions to help others and aid in troubleshooting, organising and teaching tutorials and improving documentation are all priceless contributions to the project. For further details on how you can contribute to the project, as well as general guidelines for our contributors, please refer to [Contributing to pyspi](../../development/development/contributing-to-pyspi.md).&#x20;

***

> ### _**Do I need to normalise my dataset before applying pyspi?**_

When passing your dataset into the Calculator object, _pyspi_ will automatically _**z-**_**score** each process along the _time_ axis by default (see [API reference](../../information-about-pyspi/api-reference/pyspi.data.data.md) for Data object).
This means that you can supply raw values to the Calculator object without having to normalise the dataset as a pre-processing step.

If you do not wish for _pyspi_ to _z-_&#x73;core your data, or you would like more control over how your data is pre-processed, you can pass `zscore=False` to the `Calculator` when instantiating.&#x20;

```python
from pyspi import Calculator
import numpy as np

# your dataset
data = np.random.randn(5, 500)

# instantiate a Calculator object as usual and turn off z-scoring
calc = Calculator(dataset=data, zscore=False)

# no detrending and no z-scoring (detrend=False is the default)
calc = Calculator(dataset=data, detrend=False, zscore=False)
```

The `normalise=` argument of pyspi 2.x still works, with a `DeprecationWarning`, but `zscore=` replaces it.

***

> ### _**Can I distribute pyspi calculations across a cluster?**_

Yes.
If you are analysing many MTS, the most efficient approach is usually to compute each dataset in its own single-core job, for example as a job array that runs the `pyspi` command line once per dataset:

```bash
pyspi compute --data "datasets/${PBS_ARRAY_INDEX}.npy" --config benchmarked_p90 \
    --checkpoint-dir "results/${PBS_ARRAY_INDEX}/"
```

With `--checkpoint-dir`, each SPI is saved as it finishes, so a job killed at its walltime limit resumes where it stopped when it is run again.
[Running at scale](advanced-usage/distributing-calculations-on-a-cluster.md#running-at-scale) has more, and our older guide to running _pyspi_ jobs on a PBS-type cluster with the [_pyspi_ distribute](https://github.com/DynamicsAndNeuralSystems/pyspi-distribute) repository is [here](advanced-usage/distributing-calculations-on-a-cluster.md).&#x20;

***

> ### _**How can I cite pyspi in my work?**_&#x20;

If you used _pyspi_ in your work, it would be greatly appreciated if you [cite the original authors](../../welcome-to-pyspi/citing-pyspi.md). Feel free to star our [GitHub repository](https://github.com/DynamicsAndNeuralSystems/pyspi) if you find our package useful, as this also helps to increase awareness in the time-series analysis community.&#x20;

***

> ### _**Can I run pyspi on my operating system?**_

_pyspi_ is designed with cross-platform compatibility in mind and can be run on various operating systems, ensuring a wide range of users have access to pyspi and all of it features. Specifically, _pyspi_ currently supports:

* **Linux (Python >= 3.11)**
* **MacOS (Python >= 3.11)**
* **Windows (Python >= 3.11; not covered by the test suite)**

In all cases, ensure that you have the required version of Python installed, as _pyspi_ is a python-based package. We actively monitor and work on compatibility issues that may arise with new updates to these operating systems. Users are encouraged to report any compatibility issues they encounter on our [GitHub issues page](https://github.com/DynamicsAndNeuralSystems/pyspi/issues), helping us improve _pyspi_ for all users.&#x20;

***

> ### _**Are there examples showcasing a complete pipeline using pyspi?**_

Yes.
The [tutorial notebook](https://github.com/DynamicsAndNeuralSystems/pyspi/blob/main/demos/pyspi_tutorial.ipynb) in the _pyspi_ repository walks through the pyspi 3 API, and further examples are available in the [Usage Examples](walkthrough-tutorials/) section.
If you want to share a notebook with additional pipelines or specific use cases, please feel free to contact us.&#x20;

***

> ### _**How can I save my results from pyspi?**_&#x20;

Once you have computed the SPIs for your dataset, save the results with `calc.save()` and read them back with `pyspi.load_table()`:

```python
import numpy as np
import pyspi
from pyspi import Calculator
from pyspi.data import load_dataset

# compute the SPIs as usual
calc = Calculator(dataset=load_dataset("forex"), config="fast")
calc.compute()

# save the results
calc.save("forex_results.npz")

# load them back: the same table as calc.table
table = pyspi.load_table("forex_results.npz")
table["cov_EmpiricalCovariance"]
```

The `.npz` file holds the values together with the quality codes, the errors and not-appropriate reasons, and a record of the run (config, pre-processing, and the pyspi and dependency versions).
`pyspi.load_results("forex_results.npz")` returns all of these, and `pyspi.feature_vector(table)` flattens a loaded table to one value per independent pair, for machine learning.
`calc.save("results.csv")` writes the values only, as a one-way export for looking at small results.

Results tables pickled by pyspi 2.x cannot be loaded by pyspi 3; recompute them and save them as `.npz`.

***

> ### _**Why are some of my values NaN?**_

Every value in `calc.table` is a real, finite number or NaN, and `calc.quality` gives each cell a code from `pyspi.Quality` that says why it is NaN.
An SPI that is **not appropriate** for your data (for example, too few observations, or tied values for an estimator that needs distinct ones) has its reason in `calc.not_appropriate` and is not counted as failed; an SPI that raised an **error** has its message in `calc.errors`.
`calc.summary()` counts both.
See [Troubleshooting](../installation/troubleshooting.md) and [Getting Started](walkthrough-tutorials/getting-started-a-simple-demonstration.md) for details.

***

> ### _**Can pyspi use several cores, and resume an interrupted run?**_

Yes.
`calc.compute(n_jobs=4)` computes SPIs in four worker processes (`n_jobs=-1` uses every core), and `calc.compute(checkpoint_dir="checkpoints")` writes each SPI to that directory as it finishes, so re-running the same computation resumes from the finished SPIs.
A checkpoint directory belongs to one run: it is refused for a different dataset, config or pre-processing, or for other pyspi or dependency versions.
On macOS and Windows, call `compute` with `n_jobs > 1` inside an `if __name__ == "__main__":` block:

```python
import numpy as np
from pyspi import Calculator

if __name__ == "__main__":
    data = np.random.randn(5, 500)
    calc = Calculator(dataset=data, config="fast")
    calc.compute(n_jobs=4, checkpoint_dir="checkpoints")
    calc.save("results.npz")
```

Because SPIs that share intermediate results run in the same worker, the speed-up within one dataset is limited; with many datasets, computing each in its own single-core process usually scales better.
On macOS, prefer `n_jobs=1` for a single dataset (see [Troubleshooting](../installation/troubleshooting.md)).

***

> ### _**I used pyspi 2.x. What do I need to change?**_

Most code needs only new argument names: `subset=` and `configfile=` become `config=` (with `subset="all"` becoming `config="full"`), and `normalise=` becomes `zscore=`.
The old names still work in pyspi 3, with a `DeprecationWarning`.
Every `Calculator` argument after `dataset` must now be passed by keyword.
Some SPIs were renamed, removed or added, and some values changed; the changelog's [migration table](https://github.com/DynamicsAndNeuralSystems/pyspi/blob/main/CHANGELOG.md#migrating-from-2x) lists every change.

***
