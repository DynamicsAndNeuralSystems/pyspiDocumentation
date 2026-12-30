---
cover: ../../../.gitbook/assets/dist_sim.png
coverY: -125.19051262433052
layout:
  width: default
  cover:
    visible: true
    size: full
    mask: none
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Distance Similarity

## Distance Similarity SPIs Overview

Distance-based similarity measures aim to establish similarity or independence based on the pairwise distance between bivariate observations. The methods presented in this section follow the definitions of the following toolboxes, and use their implementations where the descriptions below say so:

* For distance correlation (and related) statistics, as well as reproducing kernel Hilbert space (RKHS)-based statistics, the [_Hypothesis Testing in Python_](https://github.com/neurodata/hyppo) (hyppo) package.
* For dynamic time warping (and related) statistics, the [_tslearn_](https://github.com/tslearn-team/tslearn) package.

Some of these statistics are distances or alignment costs, for which a lower value means that the two time series are more alike.
They carry the keyword `inverted`.

***

> ## Barycenter
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, nonlinear, signed, bivariate, time-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `bary`
>
> _<mark style="color:red;">Key References</mark>_: [_\[1\]_](https://lig-membres.imag.fr/bisson/cours/M2INFO-AIW-ML/papers/PetitJean11.pdf), Cuturi & Blondel (2017), _Proc. 34th Int. Conf. Mach. Learn._, PMLR 70, 894

A barycenter (or Fréchet mean) is a (univariate) time series that minimizes the sum of squared distances between MTS. The [_tslearn_](https://github.com/tslearn-team/tslearn) package provides functions to obtain barycenters by minimising the sum-of-squares of the following distance metrics:

* Alignment via expectation maximisation (`dtw`).
* Alignment via a differential loss function (`softdtw`).

For each pair of time series we compute the barycenter $$b$$ and summarise it by an alignment-adjusted correlation (modifier `corr`),

$$
\frac{2\,\overline{b^2}}{e} - 1,
$$

where $$\overline{b^2}$$ is the mean of the squared barycenter and $$e$$ is the average of the mean squares of the two time series.
This is the share of the pair's amplitude that survives averaging after the two series have been optimally aligned.
For a barycenter computed without alignment (the plain average of the two series), the same formula gives Pearson's correlation coefficient when the series are _z_-scored.
The barycenter does not depend on the order of the pair, so the statistic is undirected.

The value is at least −1 but can exceed 1, because an alignment can repeat samples of high amplitude, as for time series with sparse large spikes.
The `softdtw` barycenter is smoothed, so identical time series give a value below 1.
The `dtw` barycenter is found by an iteration that starts from the plain average and stays near it when the pair is out of phase, so a time-shifted copy of a smooth time series can score as low as an independent pair.

<details>

<summary>Barycenter Estimators</summary>

* `bary_dtw_corr`
* `bary_softdtw_corr`

</details>

***

> ## Cross Distance Correlation
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: directed, nonlinear, bivariate, time-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `dcorrx`
>
> _<mark style="color:red;">Key References</mark>_<mark style="color:red;">:</mark> [_\[1\]_](https://arxiv.org/abs/1907.02088)

The cross-distance correlation quantifies the independence between two univariate time series based on distance correlation. This measure is the sum of the (unbiased) distance correlations between time series `x` and the values of time series `y` a number of samples later, over the lags from zero up to a given maximum, each weighted by the fraction of the series that overlaps at that lag. We include both a low-order (`maxlag-1`) and a high-order (`maxlag-10`) assumption of the number of relevant lags.

The measure is directed: in the matrix of values the row is the source `x` and the column is the target `y`.
Because it is a sum over lags rather than an average, values at `maxlag-10` are not on the same scale as values at `maxlag-1`.
A time series with fewer than four samples more than the maximum lag is not appropriate and gives NaN.

<details>

<summary>Cross Distance Correlation Estimators</summary>

* `dcorrx_maxlag-1`
* `dcorrx_maxlag-10`

</details>

***

> ## Cross Multiscale Graph Correlation
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: directed, nonlinear, bivariate, time-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `mgcx`
>
> _<mark style="color:red;">Key References</mark>_<mark style="color:red;">:</mark> [_\[1\]_](https://arxiv.org/abs/1907.02088)

The cross-multiscale graph correlation is defined similarly to Cross Distance Correlation (`dcorrx`) but uses lagged MGCs instead of lagged distance correlations. We include both a low-order (`maxlag-1`) and a high-order (`maxlag-10`) assumption of the number of relevant lags.

As for `dcorrx`, the measure is directed, with the source on the row and the target on the column.
A time series with fewer than five samples more than the maximum lag is not appropriate and gives NaN.

<details>

<summary>Cross Multiscale Graph Correlation Estimators</summary>

* `mgcx_maxlag-1`
* `mgcx_maxlag-10`

</details>

***

> ## Cross Pairwise Distance
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, nonlinear, bivariate, time-dependent, strength, inverted.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `xpdist`

The cross pairwise distance is the Euclidean distance between two time series when one is allowed to shift in time against the other, up to a maximum lag.
At each lag from zero up to the maximum (modifier `tau`, so `tau-1` allows a shift of one sample), the two series are paired with that offset, and the samples that fall off each end are compared with the first or last sample of the other series.
The cost of the pairing is the square root of the sum of squared differences divided by the series length _T_.
The smaller of the costs of shifting forwards and backwards is kept, so the value does not depend on the order of the pair.
The statistic is the minimum (`min`) or the mean (`mean`) of these costs over the lags.
The modifier `rmse` marks the division by $$\sqrt{T}$$, which makes values comparable between time series of different lengths.

The value is a distance, so lower means that the two time series are more alike.
With no shift it is the root-mean-square difference between the two series.
Each shifted pairing is one of the alignments that dynamic time warping searches over, so the value is never below the unconstrained DTW distance divided by $$\sqrt{T}$$.

<details>

<summary>Cross Pairwise Distance Estimators</summary>

* `xpdist_euclidean_tau-1_min_rmse`
* `xpdist_euclidean_tau-1_mean_rmse`

</details>

***

> ## Distance Correlation
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, nonlinear, bivariate, contemporaneous, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `dcorr`
>
> _<mark style="color:red;">Key References</mark>_:[ _\[1\]_](https://arxiv.org/pdf/0803.4101)

Distance correlation is used to infer the independence between two random variables via pairwise distance metrics and hypothesis tests. The sample distance correlation is computed by summing over the entry-wise product of Euclidean distance matrices. This statistic is biased, however an unbiased estimator can be obtained by first double-centering the distance matrices. Although any pairwise distance metric can be used, here we only use Euclidean distance because distance correlation computed with this metric has been shown to be universally consistent (asymptotically converging to the true value). We compute both the biased (`dcorr_biased`) and unbiased (`dcorr`) statistics, whose values match those of the [_hyppo_](https://github.com/neurodata/hyppo) package.

The unbiased statistic estimates the squared distance correlation and can be slightly negative for independent time series, whereas the biased statistic is a distance correlation in \[0, 1], so the two are on different scales.
Each time series is treated as a sample of _T_ observations, so the order of the time points is ignored.

<details>

<summary>Distance Correlation Estimators</summary>

* `dcorr`
* `dcorr_biased`

</details>

***

> ## Dynamic Time Warping
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, nonlinear, bivariate, time-dependent, strength, inverted.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `dtw`
>
> _<mark style="color:red;">Key References:</mark>_ [_\[1\]_](https://ieeexplore.ieee.org/document/1163055)

Dynamic time warping (DTW) extends the ideas of measuring the pairwise Euclidean distance between time series by allowing for potentially dilated time series of variable size. Specifically, DTW finds the minimum distance between two time series through alignment (shifting and dilating of the sequences). This algorithm (and many outlined below) also includes the Sakoe-Chiba band and the Itakura parallelogram global constraints on the alignments to prevent pathological warpings. We compute this statistic, with the values of the [_tslearn_](https://github.com/tslearn-team/tslearn) package, for three settings:

* No constraints (no modifier).
* The band (modifier `constraint-sakoe-chiba`), whose radius is set from the series length _T_ (`radius-auto`): the smaller of 10% of _T_ and $$1.5\sqrt{T}$$, and at least 10 samples.
* The parallelogram (`constraint-itakura`), with a maximum slope of 2.

The value is a distance, so lower means that the two time series are more alike.

<details>

<summary>Dynamic Time Warping Estimators</summary>

* `dtw`
* `dtw_constraint-itakura`
* `dtw_constraint-sakoe-chiba_radius-auto`

</details>

***

> ## Heller-Heller-Gorfine Independence Criterion
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, nonlinear, bivariate, contemporaneous, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `hhg`
>
> _<mark style="color:red;">Key References</mark>_<mark style="color:red;">:</mark> [_\[1\]_](https://academic.oup.com/biomet/article-abstract/100/2/503/202568?redirectedFrom=fulltext)

The Heller-Heller-Gorfine (HHG) method yields an RKHS-based statistic that uses the ranks of random variables to obtain sample kernel matrices, rather than their distances. The value of this SPI is that of the statistic in the [_hyppo_](https://github.com/neurodata/hyppo) package.

The statistic is a sum over pairs of time points that is not normalised, so it grows with the length of the time series.

<details>

<summary>Heller-Heller-Gorfine Independence Criterion Estimator</summary>

* `hhg`

</details>

***

> ## Hilbert-Schmidt Independence Criterion
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, nonlinear, bivariate, contemporaneous, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `hsic`
>
> _<mark style="color:red;">Key References</mark>_: [_\[1\]_](https://proceedings.neurips.cc/paper_files/paper/2007/file/d5cfead94f5350c12c322b5b664544c1-Paper.pdf)

The Hilbert-Schmidt Independence Criterion (HSIC) is an RKHS-based statistic that quantifies a statistical dependence between random variables via a sample kernel matrix. As with distance correlation, HSIC yields a biased statistic, where the unbiased (and consistent) estimator can be derived by double centering the kernel distance matrix. Both `biased` and `unbiased` (no modifier) estimators follow the definition in [_hyppo_](https://github.com/neurodata/hyppo), with a Gaussian kernel.

Each time series is given its own kernel width, the median distance between its samples, so the value does not depend on the order of the pair.
As for distance correlation, the biased and unbiased estimators are on different scales, and the unbiased one can be slightly negative for independent time series.

<details>

<summary>Hilbert-Schmidt Independence Criterion Estimators</summary>

* `hsic`
* `hsic_biased`

</details>

***

> ## Longest Common Subsequence
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, nonlinear, bivariate, time-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `lcss`
>
> _<mark style="color:red;">Key References:</mark>_ [_\[1\]_](https://www.researchgate.net/publication/3943235_Discovering_similar_multidimensional_trajectories)

The longest common subsequence (LCSS) generalises ideas from DTW by measuring the similarity between continuous subsections of time series, rather than the entire time series themselves, subject to distance thresholds and alignment constraints. We use the default threshold from the [_tslearn_](https://github.com/tslearn-team/tslearn) package (ε = 1), and include the three global constraints:

* No constraints (no modifier)
* The band (modifier `constraint-sakoe-chiba`), with a radius of one sample
* The parallelogram (`constraint-itakura`), with a maximum slope of 2

The value is the length of the longest common subsequence divided by the series length, so it lies in \[0, 1] and larger means that the two time series are more alike.
Under a constraint, only pairs of samples inside the band may be matched.

<details>

<summary>Longest Common Subsequence Estimators</summary>

* `lcss`
* `lcss_constraint-itakura`
* `lcss_constraint-sakoe-chiba`

</details>

***

> ## Matrix Profile Distance
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, nonlinear, bivariate, time-dependent, strength, inverted.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `mpdist`
>
> _<mark style="color:red;">Key References:</mark>_ Gharghabi et al. (2018), _IEEE ICDM 2018_, 965; Gharghabi et al. (2020), _Data Min. Knowl. Discov._ 34, 1104

The matrix profile distance (MPdist) is small when two time series share enough similar subsequences, wherever and in whatever order these occur.
This differs from alignment distances such as DTW and LCSS, which match the two series in time order.
Every subsequence of `m` samples (`m-50` means 50 samples) in each series is matched to its nearest subsequence anywhere in the other, using the _z_-normalised Euclidean distance.
The nearest-neighbour distances in both directions are pooled, and the value is the _k_-th smallest, where _k_ is 5% of the summed length of the two series (rounded up).

The value lies in $$[0, 2\sqrt{m}]$$, and lower values mean that the series are more alike.
It is not a metric, and it does not change when either series is shifted or rescaled by a positive factor.
Any two smooth series have similar short subsequences, so autocorrelation alone lowers the value.
Here _k_ counts from 1, as in the original paper, whereas the `mpdist` function of the _stumpy_ package counts from 0 and so by default returns the next larger distance.
Every subsequence of one series is compared with every subsequence of the other, so the cost grows with the square of the series length.
Series shorter than 2`m` (100 samples here) are not appropriate and give NaN.

<details>

<summary>Matrix Profile Distance Estimator</summary>

* `mpdist_m-50`

</details>

***

> ## Multiscale Graph Correlation
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, nonlinear, bivariate, contemporaneous, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `mgc`
>
> _<mark style="color:red;">Key References</mark>_: Shen, Priebe & Vogelstein (2020), _J. Am. Stat. Assoc._ 115, 280

Multiscale graph correlation (MGC) is a generalisation of distance correlation that is designed to overcome its limitations in inferring nonlinear relationships such as circles and parabolas. Specifically, the algorithm truncates the Euclidean distance matrices (the procedure at the core of distance correlation) at an optimal threshold. MGC also includes a smoothing function that is intended to remove any bias introduced by disconnected components in the graph introduced by truncating the distance matrix. Only this unbiased estimator is included here (as in [_hyppo_](https://github.com/neurodata/hyppo)).

<details>

<summary>Multiscale Graph Correlation Estimator</summary>

* `mgc`

</details>

***

> ## Pairwise Distance
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, nonlinear, bivariate, contemporaneous, strength, inverted.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `pdist`

Pairwise distance between time-series, computed using _sklearn's_ [pairwise distance function](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.pairwise_distances.html) using the following distance metrics:

* Cityblock
* Chebyshev
* Canberra
* Braycurtis

Each time series is treated as a vector of _T_ values, so the order of the time points is ignored.
The value is a distance, so lower means that the two time series are more alike.

<details>

<summary>Pairwise Distance Estimators</summary>

* `pdist_cityblock`
* `pdist_chebyshev`
* `pdist_canberra`
* `pdist_braycurtis`

</details>

***

> ## Soft Dynamic Time Warping
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, nonlinear, bivariate, time-dependent, strength, inverted.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `softdtw`
>
> _<mark style="color:red;">Key References</mark>:_ [_\[1\]_](https://proceedings.mlr.press/v70/cuturi17a.html)

Soft dynamic time warping uses a smoothed formulation of DTW to optimize the minimal-cost alignment as a differentiable loss function. This method follows the [_tslearn_](https://github.com/tslearn-team/tslearn) package (with the default hyperparameter, γ = 1), and includes three settings:

* No constraints (no modifier)
* The band (modifier `constraint-sakoe-chiba`), with a radius of one sample
* The parallelogram (`constraint-itakura`), with a maximum slope of 2

The value is the raw alignment cost, for which lower means that the two time series are more alike.
It is not a distance: it can be negative (and is for most pairs of _z_-scored time series), and it is not zero for two identical time series.

<details>

<summary>Soft Dynamic Time Warping Estimators</summary>

* `softdtw`
* `softdtw_constraint-itakura`
* `softdtw_constraint-sakoe-chiba`

</details>

***
