---
cover: >-
  https://images.unsplash.com/photo-1676311522524-fa7c0bffd644?crop=entropy&cs=srgb&fm=jpg&ixid=M3wxOTcwMjR8MHwxfHNlYXJjaHwxfHx0cm91Ymxlc2hvb3Rpbmd8ZW58MHx8fHwxNzEyMjczODIwfDA&ixlib=rb-4.0.3&q=85
coverY: 0
---

# Troubleshooting

This page collects solutions to common problems when installing and first running _pyspi_.
If you encounter a problem that is not covered here, please raise an issue on our [GitHub repository](https://github.com/DynamicsAndNeuralSystems/pyspi/issues), including your operating system, Python version and the full error message.

***

## Installation

***

{% hint style="danger" %}
### pip installs pyspi 2.x, or finds no matching version
{% endhint %}

{% hint style="success" %}
_pyspi_ 3 requires Python 3.11 or newer.
On an older Python, pip either reports that no matching distribution was found or silently installs the last 2.x release, which still needs Java.
Check your Python version and the installed _pyspi_ version:

```bash
python --version
python -c "from importlib.metadata import version; print(version('pyspi'))"
```

If either is too old, create a new environment with Python 3.11 or newer (see [Installation](README.md)) and install _pyspi_ there.
{% endhint %}

***

{% hint style="danger" %}
### Errors mentioning Java, JPype, the JVM or infodynamics.jar
{% endhint %}

{% hint style="success" %}
_pyspi_ 3 does not use Java.
An error about `JAVA_HOME`, `jpype`, a missing JVM DLL or `infodynamics.jar` means that _pyspi_ 2.x is installed in the environment you are running.
Install _pyspi_ 3 in a fresh environment with Python 3.11 or newer (see [Installation](README.md)).
The [changelog](https://github.com/DynamicsAndNeuralSystems/pyspi/blob/main/CHANGELOG.md) lists what changed from 2.x, including the `Calculator` API and SPI names.
{% endhint %}

***

{% hint style="danger" %}
### Building dtaidistance fails on Linux ARM (aarch64)
{% endhint %}

{% hint style="success" %}
The `dtaidistance` dependency publishes binary wheels for Linux x86\_64, macOS and Windows, but not for Linux on ARM (aarch64), where pip builds it from source.
Install a C compiler and the Python development headers first (for example `sudo apt install build-essential python3-dev` on Debian or Ubuntu), then rerun `pip install pyspi`.
{% endhint %}

***

{% hint style="danger" %}
### Windows
{% endhint %}

{% hint style="success" %}
_pyspi_ is tested on Linux and macOS.
Its dependencies publish Windows wheels, so `pip install pyspi` is expected to work, but Windows is not part of the test suite.
If you hit a Windows-specific problem, running _pyspi_ under the [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/en-us/windows/wsl/install) is the most reliable workaround; please also report it as an issue.
{% endhint %}

***

## First run

***

{% hint style="danger" %}
### Some SPIs return NaN
{% endhint %}

{% hint style="success" %}
Every value in `calc.table` is a real, finite number or NaN, and `calc.quality` gives each cell a code from `pyspi.Quality` that says which.
`Quality.GOOD` (0) is a finite value; every other code says why the value is NaN: `ERROR` (1), `NAN` (2, undefined or not appropriate, and every diagonal cell), `INF` (3), `NEG_INF` (4) or `COMPLEX` (5).

A NaN from an SPI has one of two causes:

* **Not appropriate**: the SPI ran as intended, but the data cannot support its estimate (too few observations, tied values, and so on).
  The reason is in `calc.not_appropriate` (or `calc.pair_not_appropriate` for single pairs), and the SPI is not counted as failed.
* **Error**: something went wrong.
  The message is in `calc.errors` (or `calc.pair_errors` for single pairs).

`calc.summary()` counts both (`n_failed` and `n_not_appropriate`) and lists their identifiers.
For example, the Kozachenko–Leonenko entropy is undefined for tied values, so on quantised data such as the bundled `forex` dataset the five SPIs built on it (`je_kozachenko`, `ce_kozachenko`, `cce_kozachenko_n-5`, `xme_kozachenko_k1` and `si_kozachenko_k-1`) are not appropriate.
The Kraskov (KSG) SPIs still run on tied data, because they break ties with a tiny, fixed-seed jitter.
{% endhint %}

***

{% hint style="danger" %}
### "Constant process(es) ...: each has no variation"
{% endhint %}

{% hint style="success" %}
No pairwise statistic is defined for a process that never changes, so `Data` (and therefore `Calculator`) raises a `ValueError` naming each constant process, whether or not `zscore` is set.
With `detrend=True`, a process that is exactly linear is refused too, since nothing is left once its trend is removed.
Remove these processes from the dataset before computing.
A process containing NaN or Inf is refused in the same way, with the error "Dataset ... contains non-finite values (NaN/inf) in processes: ...".
{% endhint %}

***

{% hint style="danger" %}
### RuntimeError: "pyspi could not start the worker processes"
{% endhint %}

{% hint style="success" %}
On macOS and Windows, the worker processes of `calc.compute(n_jobs=...)` start by re-importing your script.
A script that computes with more than one worker must therefore do so inside an `if __name__ == "__main__":` block:

```python
import numpy as np
from pyspi import Calculator

if __name__ == "__main__":
    dataset = np.random.default_rng(42).standard_normal((5, 500))
    calc = Calculator(dataset=dataset, config="fast")
    calc.compute(n_jobs=4)
```

A program read from standard input (`python -`) cannot start workers this way at all; save it to a file first.
{% endhint %}

***

{% hint style="danger" %}
### "The compiled dtaidistance C library is not available"
{% endhint %}

{% hint style="success" %}
This message comes from the `dtaidistance` dependency when part of its compiled library cannot be loaded (on macOS, for example, when the OpenMP runtime it was built against is missing).
It is harmless: the dynamic time warping SPIs fall back to `dtaidistance`'s Python implementation, which gives the same values more slowly.
{% endhint %}

***

{% hint style="danger" %}
### Parallel computation is slow on macOS
{% endhint %}

{% hint style="success" %}
With `n_jobs > 1`, _pyspi_ pins each worker's BLAS and OpenMP thread pools to one thread to avoid oversubscription.
The Accelerate BLAS used on macOS cannot be pinned this way, so on macOS prefer `n_jobs=1` for a single dataset, and parallelise across datasets instead.
{% endhint %}

***
