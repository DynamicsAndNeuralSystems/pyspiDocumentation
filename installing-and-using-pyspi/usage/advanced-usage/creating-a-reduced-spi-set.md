---
cover: >-
  https://images.unsplash.com/photo-1555066931-4365d14bab8c?crop=entropy&cs=srgb&fm=jpg&ixid=M3wxOTcwMjR8MHwxfHNlYXJjaHw2fHxjb2RlfGVufDB8fHx8MTcxMDUzODA2NHww&ixlib=rb-4.0.3&q=85
coverY: 0
---

# Creating a reduced SPI set

Besides the [bundled SPI sets](../../../information-about-pyspi/spis/spi-subsets.md), the `Calculator` accepts your own config: a YAML file listing the SPIs to compute, passed by its path as `config`.
You can create one by filtering a bundled config by keyword, or by writing it by hand.

## Filtering an SPI Set

If you would like to filter SPIs based on their corresponding keywords, you can do so using the **`filter_spis`** function in _pyspi_.
It writes a new config file containing the reduced SPI set, which you can then provide to the `Calculator` object.&#x20;

As an example, let's use the filter to obtain a set of SPIs with the keywords `linear` and `signed`:

```python
from pyspi.utils import filter_spis

# let's only select SPIs with the keywords "linear" and "signed"
# we will need to provide these keywords in a list
keywords = ["linear", "signed"]

# writes linear_signed.yaml in the current directory
filter_spis(keywords=keywords, output_name="linear_signed")
```

An SPI is kept only if it carries every keyword.
`output_name` is the file name without its `.yaml` suffix; if it is left out, a random name is used.
The function prints a summary of how many SPIs matched and where the file was written.

_Note_ that here we do not specify a source config. By **default**, the `filter_spis` function filters the bundled **`full`** config (containing the full set of SPIs).
To filter another bundled set, or your own YAML file, pass its name or path with the optional keyword `configfile`.

<details>

<summary>[OPTIONAL] Filtering from another config</summary>

Here, we tell the filter function to start from the bundled `fast` set, and then from a custom YAML file `myconfig.yaml` located in the current working directory:

```python
filter_spis(keywords=keywords, output_name="fast_linear_signed", configfile="fast")
filter_spis(keywords=keywords, output_name="my_linear_signed", configfile="./myconfig.yaml")
```

A custom config must follow the structure of a _pyspi_ YAML file, otherwise the filter function will not work as expected. See [manually specifying a reduced set](creating-a-reduced-spi-set.md#manually-specifying-a-reduced-set) for the structure _pyspi_ expects.

</details>

We should obtain a reduced set of SPIs with the keywords "linear" and "signed". Let's now compute this reduced set on some data:

```python
from pyspi import Calculator
import numpy as np

data = np.random.randn(3, 100)  # your time series data
calc = Calculator(dataset=data, config="linear_signed.yaml")

# print the number of SPIs initialised in the Calculator instance
print(calc.n_spis)
```

With pyspi 3.0.0 this set holds 43 SPIs.
To see the keywords that each SPI in a Calculator carries, use `calc.get_stat_labels()`; the [glossary](../../../information-about-pyspi/spis/glossary-of-terms.md) describes them.

***

## Manually specifying a reduced set

You can use a subset of the SPIs by copying one of the bundled config files to a local directory and manually removing those you don't want the calculator to compute.
The bundled configs live in the `configs` folder of the _pyspi_ package, one YAML file per set (`full.yaml`, `fast.yaml`, `sonnet.yaml`, ...).
First, copy <mark style="color:red;">**`full.yaml`**</mark> to your workspace:

```python
import shutil
from pathlib import Path
import pyspi

# choose the location where you would like to save the copy
destination = "./myconfig.yaml"
# the bundled full config, in the pyspi package directory
source = Path(pyspi.__file__).parent / "configs" / "full.yaml"
shutil.copy(source, destination)
```

Once you've got a local copy, edit the file to remove any SPIs you're not interested in.
A minimal configuration file might look like the following if you're only interested in computing a covariance matrix using the _maximum likelihood estimator_:

{% code title="myconfig.yaml" %}
```yaml
# Basic statistics
.statistics.basic:
  # Covariance
  Covariance:
    labels:
      - undirected
      - linear
      - signed
      - multivariate
      - contemporaneous
    configs:
      # Maximum likelihood estimator
      - estimator: EmpiricalCovariance
```
{% endcode %}

The file maps each _pyspi_ module (such as `.statistics.basic`) to the SPI classes to take from it, by class name.
Each class entry may have the keys:

* `configs`: a list with one entry per SPI to compute, each giving the parameters of that SPI (and optionally its own `labels`).
  A class with no `configs` key, or written as a bare `Covariance:` line, is computed once with its default parameters.
* `labels`: keywords added to those the SPI class already carries, used by `filter_spis` and `calc.get_stat_labels()`.
* `dependencies`: present in the bundled configs; it may be left empty or omitted.

Any other key is refused with an error, so a misspelt key (such as `config:` for `configs:`) cannot silently compute the SPI with its default parameters.

When you instantiate the calculator, pass the path of your bespoke configuration file as `config`:

```python
from pyspi import Calculator

calc = Calculator(dataset=dataset, config="myconfig.yaml")
```

Then use the calculator as normal (see [Getting Started](../walkthrough-tutorials/getting-started-a-simple-demonstration.md)).&#x20;

{% hint style="info" %}
A custom config can also include SPIs that are not in any bundled set, such as nearly all of those removed from `full` in pyspi 3.0.
Config files written for pyspi 2.x may need updating, as some classes and parameters changed; see the changelog's [migration table](https://github.com/DynamicsAndNeuralSystems/pyspi/blob/main/CHANGELOG.md#migrating-from-2x).
{% endhint %}
