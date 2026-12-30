---
cover: >-
  https://images.unsplash.com/photo-1634117622592-114e3024ff27?crop=entropy&cs=srgb&fm=jpg&ixid=M3wxOTcwMjR8MHwxfHNlYXJjaHwyfHxzdGF0aXN0aWNzfGVufDB8fHx8MTcxMzkyNDc2OXww&ixlib=rb-4.0.3&q=85
coverY: 0
---

# Basic Statistics

## Basic SPIs Overview

In this section, we detail the SPIs that we have categorised as 'basic statistics'. These include SPIs that are foundational to statistical analysis, often because they are widely applicable, relatively straightforward to understand and compute, and can form the basis for more complex methods.&#x20;

***

> ## Chatterjee's Rank Correlation
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: directed, nonlinear, bivariate, contemporaneous/time-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `xi`
>
> _<mark style="color:red;">Key Reference:</mark>_ Chatterjee (2021), _J. Am. Stat. Assoc._ 116, 2009

Chatterjee's rank correlation, ξ, measures how nearly one variable is a function of another, whatever the shape of that function.
The samples are sorted by the value of the source `x`, and ξ is computed from how much the rank of the target `y` changes from one sample to the next in that order:

$$
\xi_n = 1 - \frac{n \sum_{k=1}^{n-1} |r_{k+1} - r_k|}{2 \sum_{k=1}^{n} l_k (n - l_k)},
$$

where $$r_k$$ is the number of samples whose target is no larger than that of the $$k$$-th sample in the sorted order, and $$l_k$$ is the number whose target is no smaller.
As the number of samples grows, ξ tends to 0 if and only if `y` is independent of `x`, and to 1 if and only if `y` is a function of `x`, so it also detects dependence that is not monotonic, such as $$y = x^2$$.
It uses only the ranks of the two series.

The measure is directed: in the matrix of values the row is the source and the column is the target, and the value says how nearly the column process is a function of the row process.
The modifier `tau` is a lag in samples.
With `tau-0` the two series are compared at the same time points, and with `tau-1` the value says how nearly $$y_t$$ is a function of $$x_{t-1}$$.

For independent series the value can be slightly negative.
Ties in the source are broken by a fixed permutation, so values are reproducible.
A pair whose target is constant is not appropriate and gives NaN.

<details>

<summary>Chatterjee's Rank Correlation Estimators</summary>

* `xi_tau-0`
* `xi_tau-1`

</details>

***

> ## Covariance
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, linear, signed, multivariate, contemporaneous, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `cov`

The covariance matrix is estimated for a wide variety of statistical procedures. Due to the _z_-scoring of the time series, the correlation and covariance matrices are equivalent and thus the covariance statistic is within \[−1, 1]. We use _scikit-learn_ to compute the covariance matrix via two estimators:&#x20;

* Standard maximum likelihood estimate (MLE) (denoted by the modifier [`EmpiricalCovariance`](https://scikit-learn.org/stable/modules/generated/sklearn.covariance.EmpiricalCovariance.html)).
* Minimum covariance determinant ([`MinCovDet`](https://scikit-learn.org/stable/modules/generated/sklearn.covariance.MinCovDet.html)), a method for outlier removal.

The maximum likelihood estimate divides by the number of observations _T_, so for _z_-scored time series its value is $$(T-1)/T$$ times Pearson's correlation coefficient.
The minimum covariance determinant searches from a fixed random seed, so its values are reproducible.

<details>

<summary>Covariance Estimators</summary>

* `cov_EmpiricalCovariance`
* `cov_MinCovDet`

</details>

***

> ## Lag-Resolved Cross-Correlation
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected/directed/antisymmetric, linear, signed (all but onesidedpeak), bivariate, time-dependent, strength/timing.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `lagcorr`
>
> _<mark style="color:red;">Key References:</mark>_ Mitra et al. (2014), _J. Neurophysiol._ 111, 2374; Box, Jenkins, Reinsel & Ljung (2015), _Time Series Analysis: Forecasting and Control_, 5th edition, Wiley; Fulcher, Little & Jones (2013), _J. R. Soc. Interface_ 10, 20130048

The cross-correlation function is the Pearson correlation between two time series as a function of the lag between them.
The lag-resolved statistics report where on the lag axis the linear coupling of a pair sits, and which way it runs.
For a lag $$\tau$$ in samples, the correlation from a source `x` to a target `y` is

$$
r_{x \to y}(\tau) = \frac{1}{T s_x s_y} \sum_t (x_t - m_x)(y_{t+\tau} - m_y),
$$

summed over the $$T - |\tau|$$ overlapping samples, where $$m$$ and $$s$$ are the mean and standard deviation of each series.
A positive lag means that `x` leads `y`, and the value at lag 0 is Pearson's correlation coefficient.
The sum is divided by _T_ at every lag, so the correlation never exceeds 1 in magnitude, and a pure delay of _d_ samples gives $$1 - d/T$$ at its lag.
Every statistic uses the lags from −_L_ to _L_, where _L_ is given by the modifier `L` (`L-10` is 10 samples, and `L-None` is a quarter of the series length) and is never more than a quarter of the series length.

In the matrix of values the row is the source and the column is the target.
One of five statistics of the lag profile is returned:

* `lag`: the lag at which the correlation is largest in magnitude, in samples. It is positive when the row leads the column, and antisymmetric (the value for the reversed pair is its negative). It is a timing, not a strength.
* `peak`: the signed correlation at that lag. It is undirected.
* `onesided`: the correlation at one positive lag (`tau-1`, `tau-2`, `tau-3`, `tau-5` or `tau-10` samples), with the row leading. It is directed and signed, and both directions of a pair use the same lag. With `tau-1e` the lag is set for each pair from the correlation lengths of its two series, as the rounded geometric mean of the two.
* `onesidedpeak`: the largest magnitude of the correlation over the positive lags, with the row leading, up to the sum of the two correlation lengths. It is directed and not signed, and lag 0 is excluded.
* `asym`: the lead/lag asymmetry $$(S_{x \to y} - S_{y \to x}) / (S_{x \to y} + S_{y \to x})$$, where $$S_{x \to y} = \sum_{l=1}^{L} r_{x \to y}(l)^2$$. It lies in \[−1, 1], is antisymmetric, and is positive when the lagged coupling runs mostly from the row to the column.

The correlation length of a series is the first lag at which its autocorrelation falls below 1/_e_.
A lag or window set from correlation lengths is kept between 1 sample and a tenth of the series length.

For independent series the `lag` statistic is spread over the whole window of lags, so for weakly coupled pairs the short window (`L-10`) is the better choice.
The `asym` statistic does not condition on the target's own past, so a common driver that reaches `x` before `y` also makes it positive.
The lag is found on the sample grid, with no interpolation between samples.
A pair with a constant series gives NaN.

<details>

<summary>Lag-Resolved Cross-Correlation Estimators</summary>

* `lagcorr_lag_L-None`
* `lagcorr_peak_L-None`
* `lagcorr_asym_L-None`
* `lagcorr_onesided_tau-1_L-None`
* `lagcorr_onesided_tau-2_L-None`
* `lagcorr_onesided_tau-3_L-None`
* `lagcorr_onesided_tau-5_L-None`
* `lagcorr_onesided_tau-10_L-None`
* `lagcorr_onesided_tau-1e_L-None`
* `lagcorr_onesidedpeak_L-None`
* `lagcorr_lag_L-10`
* `lagcorr_peak_L-10`
* `lagcorr_asym_L-10`

</details>

***

> ## Partial Correlation
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, linear, signed, multivariate, contemporaneous, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `pcorr`
>
> _<mark style="color:red;">Key Reference:</mark>_ Marrelec et al. (2006), _NeuroImage_ 32, 228

The partial correlation is the correlation between two time series at lag 0 after the linear influence of every other time series in the dataset has been removed from both.
It is computed from the precision matrix $$P$$ (the inverse of the covariance matrix) of all the processes as

$$
\rho_{ij} = -\frac{P_{ij}}{\sqrt{P_{ii} P_{jj}}},
$$

and lies in \[−1, 1].
The value for a pair therefore depends on which other processes are in the dataset.
The precision matrix is taken from one of six covariance estimators in _scikit-learn_, named by the modifier:

* Standard maximum likelihood estimate ([`EmpiricalCovariance`](https://scikit-learn.org/stable/modules/generated/sklearn.covariance.EmpiricalCovariance.html)). For this estimator the partial correlation is the Pearson correlation of the residuals of the two series after each is regressed on the remaining processes by ordinary least squares.
* Minimum covariance determinant ([`MinCovDet`](https://scikit-learn.org/stable/modules/generated/sklearn.covariance.MinCovDet.html)), a method for outlier removal.
* Lasso technique, which uses an l1-regularisation to sparsify the precision matrix ([`GraphicalLasso`](https://scikit-learn.org/stable/modules/generated/sklearn.covariance.GraphicalLasso.html)).
* Basic shrinkage covariance estimator with a fixed shrinkage coefficient of 0.1 ([`ShrunkCovariance`](https://scikit-learn.org/stable/modules/generated/sklearn.covariance.ShrunkCovariance.html)).
* The Ledoit-Wolf method for optimising the shrinkage coefficient ([`LedoitWolf`](https://scikit-learn.org/stable/modules/generated/sklearn.covariance.LedoitWolf.html)).
* Oracle approximating shrinkage, an improved method for optimising the shrinkage coefficient if the data are Gaussian ([`OAS`](https://scikit-learn.org/stable/modules/generated/sklearn.covariance.OAS.html)).

The last four shrink or sparsify the covariance before it is inverted.
When the covariance estimate is singular, for example when there are no more observations than processes, the partial correlation is not appropriate and gives NaN.
The graphical lasso solver of _scikit-learn_ can fail on strongly correlated processes, in which case `pcorr_GraphicalLasso` gives an error instead of a value.

<details>

<summary>Partial Correlation Estimators</summary>

* `pcorr_EmpiricalCovariance`
* `pcorr_GraphicalLasso`
* `pcorr_LedoitWolf`
* `pcorr_MinCovDet`
* `pcorr_OAS`
* `pcorr_ShrunkCovariance`

</details>

***

> ## Sliding-Window Correlation
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, linear, bivariate, time-dependent, strength/profile.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `swc`
>
> _<mark style="color:red;">Key References:</mark>_ Sakoğlu et al. (2010), _MAGMA_ 23, 351; Hutchison et al. (2013), _NeuroImage_ 80, 360

Sliding-window correlation summarises how strongly two time series are correlated over short stretches of the recording.
Pearson's correlation, $$r_s$$, is computed in every window of `w` consecutive samples (`w-50` means 50 samples), sliding one sample at a time, and the values are reduced to one number:

* `rms`: the root-mean-square, $$\sqrt{\langle r_s^2 \rangle}$$, which is the typical size of the local correlation, whatever its sign. This is a strength.
* `sd`: the standard deviation of $$r_s$$ over the windows, which is how much the local correlation varies along the recording. This is a profile: it describes variation over time, not the strength of a relationship.

Both lie in \[0, 1].
Because each window removes its own means and variances, they respond to relationships that exist only locally and cancel or vanish over the whole recording, such as coupling that comes and goes or changes sign.
Neither has a baseline of zero: independent series give a positive `rms`, and windowed correlations fluctuate even when the coupling is steady, so a positive `sd` does not by itself show that the coupling changes.
Compare values with each other or with surrogates instead.
Series shorter than two windows (100 samples here) are not appropriate and give NaN.

<details>

<summary>Sliding-Window Correlation Estimators</summary>

* `swc_rms_w-50`
* `swc_sd_w-50`

</details>

***

> ## Spearman's Rank-Correlation Coefficient
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, nonlinear, signed, bivariate, contemporaneous, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `spearmanr`

Spearman’s ρ is a nonparametric measure of rank correlation between variables. The use of ordinal (ranked) variables allows the statistic to capture non-linear (but monotonic) relationships between random variables. The method is implemented via function [`spearmanr`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.spearmanr.html) in [_SciPy_](https://github.com/scipy/scipy), and has a value in \[−1, 1].

<details>

<summary>Spearman's Rank-Correlation Coefficient Estimator</summary>

* `spearmanr`

</details>

***
