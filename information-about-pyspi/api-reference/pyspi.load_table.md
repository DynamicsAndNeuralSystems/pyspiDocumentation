# pyspi.load\_table

## <mark style="color:purple;">**load\_table**</mark>(_path_)

Load the results table that [`Calculator.save`](pyspi.calculator.calculator.md) wrote to a `.npz` file.

Only `.npz` files can be loaded; `.csv` is a one-way export.
The table is returned exactly as `Calculator.table` holds it.

## Example

```python
import numpy as np
import pyspi
from pyspi import Calculator

calc = Calculator(dataset=np.random.randn(3, 200), config="fabfour")
calc.compute()
calc.save("results.npz")

table = pyspi.load_table("results.npz")          # the values, as calc.table
results = pyspi.load_results("results.npz")      # the values, quality codes and run records
features = pyspi.feature_vector(table)           # one value per independent pair
```

## Parameters:

| Parameter | Type                       | Description                    |
| --------- | -------------------------- | ------------------------------ |
| `path`    | _str or path-like_         | Path of the `.npz` file.       |

## Returns

`pandas.DataFrame` - The results table: rows are processes, and columns a `(spi, process)` MultiIndex, so `table[identifier]` is that SPI's `M x M` matrix (row = source, column = target).
`table.attrs` holds the file's `schema`, `run_spec` (the config, pre-processing, and pyspi and dependency versions of the run), `run_digest`, `errors` and `not_appropriate`, and `directedness` (each SPI's symmetry trait, which `pyspi.feature_vector` uses).

## Raises:

* **ValueError**: Raised if the file does not end in `.npz`, is not a _pyspi_ results file, is malformed, or was written by a newer _pyspi_ than the one installed.
  Results tables pickled by pyspi 2.x cannot be loaded.

## Related functions

| Function | Description |
| -------- | ----------- |
| `pyspi.load_results`(path) | Load everything `Calculator.save` wrote: returns `Results(table, quality, errors, run_spec, pair_errors, not_appropriate, pair_not_appropriate)`, with `quality` a DataFrame of `pyspi.Quality` codes shaped like `table`. |
| `pyspi.feature_vector`(table, directedness=None, include\_self=False) | Flatten a results table to a `pandas.Series` with one value per independent pairwise feature, as `Calculator.feature_vector()` does, using the symmetry traits saved with the table. |
