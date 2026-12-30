---
coverY: 0
---

# Miscellaneous

## Miscellaneous SPIs Overview

A small number of methods do not fit squarely into any category listed above, and so we place them in a ‘miscellaneous’ category. Here, we outline the use of Gaussian process model fits, which follow [_scikit-learn_](https://github.com/scikit-learn/scikit-learn)_,_ cointegration, for which we use [_statsmodels_](https://github.com/statsmodels/statsmodels), and envelope correlation, for which we use [_MNE-Connectivity_](https://github.com/mne-tools/mne-connectivity), as well as statistics of the edge time series of a pair, of its extreme events, and of the tails of its joint distribution.

***

> ## Cointegration
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected/directed, linear, bivariate, time-dependent, strength, inverted (aeg).</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `coint`
>
> _<mark style="color:red;">Key References:</mark>_ [_\[1\]_](https://www.jstor.org/stable/1913236)_,_ [_\[2\]_](https://www.cambridge.org/core/books/abs/econometrics-and-economic-theory-in-the-20th-century/an-autoregressive-distributedlag-modelling-approach-to-cointegration-analysis/0A3624D5C624BED6E2A963190403653A)

If two time series are individually integrated but some linear combination of them has a lower order of integration, then the series are said to be ‘cointegrated’. We implement statistics for quantifying the cointegration of bivariate time series from two tests included in [_statsmodels_](https://github.com/statsmodels/statsmodels):&#x20;

* **Augmented Engle-Granger** (AEG, modifier `aeg`) **two-step test.**  For the AEG test, we use a lag that is inferred via either AIC (modifier `aic`) or BIC (`bic`), with a maximum lag of 10 and obtain a t-statistic (`tstat`) of the unit-root test on the residuals. The time series is first detrended by assuming either a constant (`c`) or a constant and linear trend (`ct`).
* **Johansen test** (`johansen`). For the Johansen test, we output both the maximum eigenvalue (modifier `max_eig_stat`) and the trace (`trace_stat`) of the vector error correction model. Similar to the AEG test, we also assume a constant (`order-0`) or constant and linear trend (`order-1`) and fixed autoregressive lags of 1 (`ardiff-1`) and 10 (`ardiff-10`).

The Johansen statistics do not depend on the order of the pair, so they are undirected, and a higher value is stronger evidence of cointegration.
The AEG statistic is directed: the column process is regressed on the row process, and the two orientations of a pair give different values.
A more negative AEG statistic is stronger evidence of cointegration, so these three estimators carry the keyword `inverted`.

For stationary time series, the Johansen statistics mainly measure how quickly the two processes revert to their means.
They fall steeply as the processes become more persistent, with or without coupling, so compare them only between pairs whose processes have similar autocorrelation.
A pair of linearly dependent time series, such as a time series and a rescaled copy of it, is not appropriate and gives NaN.
So do time series shorter than 22 samples for the AEG test, and shorter than 12 samples for the Johansen test with `ardiff-10`.

<details>

<summary>Cointegration Estimators</summary>

* `coint_johansen_max_eig_stat_order-0_ardiff-10`
* `coint_johansen_trace_stat_order-0_ardiff-10`
* `coint_johansen_max_eig_stat_order-0_ardiff-1`
* `coint_johansen_trace_stat_order-0_ardiff-1`
* `coint_johansen_max_eig_stat_order-1_ardiff-10`
* `coint_johansen_trace_stat_order-1_ardiff-10`
* `coint_johansen_max_eig_stat_order-1_ardiff-1`
* `coint_johansen_trace_stat_order-1_ardiff-1`
* `coint_aeg_tstat_trend-c_autolag-aic_maxlag-10`
* `coint_aeg_tstat_trend-ct_autolag-aic_maxlag-10`
* `coint_aeg_tstat_trend-ct_autolag-bic_maxlag-10`

</details>

***

> ## Edge Time Series
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, nonlinear, signed, bivariate, time-dependent, profile.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `edge`
>
> _<mark style="color:red;">Key References:</mark>_ Faskowitz, Esfahlani, Jo, Sporns & Betzel (2020), _Nat. Neurosci._ 23, 1644; Esfahlani et al. (2020), _Proc. Natl. Acad. Sci. USA_ 117, 28393; Hindriks et al. (2016), _NeuroImage_ 127, 242

The edge time series of a pair is the product of the two _z_-scored time series at each time point, $$e_t = z_x(t)\, z_y(t)$$.
Its mean over time is Pearson's correlation coefficient (times $$(T-1)/T$$), so it resolves the correlation into the contribution of each time point.
The statistics below describe how the co-fluctuation of a pair is distributed over time, not how strongly the pair is coupled, so they carry the keyword `profile`.
Each is measured relative to its expected value for a pair of serially independent Gaussian time series with the same correlation, and so is about zero for such a pair, whatever its correlation.
This separates coupling that changes over time from the variation that correlations in short windows show even when the coupling is constant.

* `excessvar`: the variance of the edge time series minus its value for a Gaussian pair, which is $$1 + r^2$$ for a correlation $$r$$ (with a correction for the finite number of samples). A positive value means that the co-fluctuation is burstier than for a Gaussian pair (the correlation comes and goes, or rides on shared events of high amplitude), and a negative value means that it is steadier. A shared modulation of the variance of the two time series, with no change in their coupling, also makes it positive.
* `topshare`: the share of the total co-fluctuation, $$\sum_t |e_t|$$, that is carried by the time points with the largest $$|e_t|$$ (`f-0-05` takes the top 5% of time points), minus its value for a Gaussian pair. It responds to coupling carried by time points of high amplitude, not to coupling that switches on at ordinary amplitude. For a positively correlated pair, a positive value means that the correlation is driven by events more than for a Gaussian pair, and a negative value means that it is spread more evenly over time; the signs swap for a negatively correlated pair.
* `acf1`: the lag-1 autocorrelation of the edge time series, minus its value for a stationary Gaussian pair with the same autocorrelations and lagged cross-correlations. A positive value means that episodes of coupling persist for longer than those correlations imply, and a negative value means that they alternate faster.

All three are undirected and signed.
The `excessvar` and `topshare` statistics do not depend on the order of the time points.
For strongly autocorrelated time series, the corrections for a finite number of samples are less accurate, because the effective number of independent samples is smaller than the series length.

<details>

<summary>Edge Time Series Estimators</summary>

* `edge_excessvar`
* `edge_topshare_f-0-05`
* `edge_acf1`

</details>

***

> ## Event Synchronisation
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected/antisymmetric, nonlinear, signed (asym), bivariate, time-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `es`
>
> _<mark style="color:red;">Key References:</mark>_ Quian Quiroga, Kreuz & Grassberger (2002), _Phys. Rev. E_ 66, 041904; Odenweller & Donner (2020), _Phys. Rev. E_ 101, 052213

Event synchronisation measures whether the extreme events of two time series occur close together in time, and which of the two tends to come first.
The events of a time series are the times at which it exceeds its own quantile, given by the modifier `q` (`q-0-95` takes the top 5% of samples, and `q-0-9` the top 10%).
A run of consecutive samples above the quantile is one event, dated at its first sample.
An event of y follows an event of x when it comes after it within a tolerance, which is set for each pair of events as half of the smallest gap between either event and its neighbours in its own time series.
Two events at the same time count as one half in each direction.
With $$c(y|x)$$ the number of events of y that follow an event of x, and $$m_x$$ and $$m_y$$ the numbers of events, there are two statistics:

* `strength`: the strength of synchronisation, $$Q = \left(c(y|x) + c(x|y)\right) / \sqrt{m_x m_y}$$, which lies in \[0, 1] and is undirected. A value of 1 means that every event has a partner in the other time series and that the two have equally many events.
* `asym`: the delay asymmetry, $$q = \left(c(y|x) - c(x|y)\right) / \sqrt{m_x m_y}$$, which lies in \[−1, 1]. It is antisymmetric (the value for the reversed pair is its negative), and with x on the row and y on the column it is positive when the events of the row process precede those of the column process.

The strength is not corrected for chance: because the tolerance grows with the gaps between events, independent time series score well above zero.
Only the upper extremes are used, and a delay is detected only when it is shorter than the tolerance.
The events depend only on the ranks of the samples, so the values do not change under any increasing transformation of either time series.
Each time series needs at least two events, so time series shorter than 22 samples (for `q-0-95`) or 12 samples (for `q-0-9`) are not appropriate and give NaN, as does a pair in which either time series has fewer than two events.

<details>

<summary>Event Synchronisation Estimators</summary>

* `es_strength_q-0-95`
* `es_asym_q-0-95`
* `es_strength_q-0-9`
* `es_asym_q-0-9`

</details>

***

> ## Gaussian Process Model Fit
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: directed, linear/nonlinear, bivariate, contemporaneous, strength, inverted.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `gpfit`
>
> _<mark style="color:red;">Key References</mark>_: [_\[1\]_](https://mlg.eng.cam.ac.uk/pub/pdf/WilRas96.pdf)

We use Gaussian process model fits as a nonparametric measure of influence of `x` on `y`. Here, we use a combination of kernels (with parameters chosen from default settings) from the scikit-learn package and compute the leave-one-out mean squared error (MSE) of their fit. The fits are computed for the dot-product kernel with inhomogenity parameter σ\_0 = 1 (`DotProduct`) and the radial basis function (RBF) kernel with length scale l = 1 (`RBF`). Each of these kernels are separately combined with the constant kernel (with a constant of 1.0) and the white kernel (with a noise level of 1).

In the matrix of values the row is the predictor `x` and the column is the predicted time series `y`.
A lower value means a better prediction, and the value is about 1 for an unrelated pair of _z_-scored time series.
The error is computed by leaving each sample out in turn, because the RBF fit can interpolate the data, which drives the error on the fitted samples to zero even for unrelated pairs.
With the dot-product kernel the model is a Bayesian linear regression, so `gpfit_DotProduct` measures linear dependence only.

<details>

<summary>Gaussian Process Model Fit Estimators</summary>

* `gpfit_DotProduct`
* `gpfit_RBF`

</details>

***

> ## Interdependence Score
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, nonlinear, bivariate, contemporaneous, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `ids`
>
> _<mark style="color:red;">Key References</mark>_: [_\[1\]_](https://www.pnas.org/doi/epdf/10.1073/pnas.2509860122)

The InterDependenceScore (IDS) is a fast and scalable measure of dependence that captures both linear and various non-linear dependencies among random variables. Based on the Hilbert-Schmidt Independence Criterion (HSIC), the IDS offers a finite-dimensional approximation of the universal kernels that can detect any type of dependence, allowing the method to scale efficeintly to large datasets.&#x20;

Unlike HSIC, the IDS is normalized to a range of \[0, 1] with a score of 0 indicating independence, and larger values corresponding to a greater degree of dependence. This implementation of the IDS is based on the code made publicly available [here](https://github.com/aradha/interdependence_scores/tree/main).&#x20;

<details>

<summary>Interdependence Score Estimator</summary>

* `ids`

</details>

***

> ## Power Envelope Correlation
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, linear, signed (all but the abs estimators), bivariate, time-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `pec`
>
> _<mark style="color:red;">Key References:</mark>_ [_\[1\]_](https://pubmed.ncbi.nlm.nih.gov/22561454/)_,_ [_\[2\]_](https://pubmed.ncbi.nlm.nih.gov/29462724/); for the band-limited estimators, also Brookes et al. (2011), _PNAS_ 108, 16783

The envelope correlation is the correlation between the two amplitude envelopes of `x` and `y`. Power envelope correlation is computed using MNE-Connectivity, where we use six combinations of parameters, including whether the method was orthogonalised (modifier `orth`), the envelopes were squared and logs were taken prior to correlation (`log`), or the absolute of the correlation coefficient was used (`abs`).

Of these six, the four without `abs` are signed, with values in \[−1, 1].

Two further estimators, one plain and one orthogonalised, use the envelopes of the two series' fluctuations in a frequency band instead of the broadband envelopes.
The band runs from `fmin` to `fmax`, in the units of the sampling frequency `fs`: with `fs-1`, `fmin-0-25` and `fmax-0-5` it is 0.25 to 0.5 cycles per sample, the upper half of the frequency range.
Each series is filtered to the band with a zero-phase Butterworth filter before its envelope is taken.
Both are signed, with values in \[−1, 1].
An envelope cannot vary faster than the width of its band, so a narrow band leaves few independent samples and a noisier correlation.
Samples affected by the filter are discarded at each end of the recording, and a series too short for this (fewer than 56 samples for this band) is not appropriate and gives NaN.

<details>

<summary>Power Envelope Correlation Estimators</summary>

* `pec`
* `pec_orth`
* `pec_log`
* `pec_orth_log`
* `pec_orth_abs`
* `pec_orth_log_abs`
* `pec_fs-1_fmin-0-25_fmax-0-5`
* `pec_orth_fs-1_fmin-0-25_fmax-0-5`

</details>

***

> ## Tail-Dependence Asymmetry
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, nonlinear, signed, bivariate, contemporaneous, profile.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `tailasym`
>
> _<mark style="color:red;">Key Reference:</mark>_ Schmidt & Stadtmüller (2006), _Scand. J. Stat._ 33, 307

Tail-dependence asymmetry compares how often two time series are jointly extreme at the top of their distributions with how often they are jointly extreme at the bottom.
The modifier `q` gives the level of the tails: `q-0-95` takes the top and bottom 5% of the samples of each time series, and `q-0-9` the top and bottom 10%.
The upper tail-dependence coefficient, $$\lambda_U$$, is the fraction of the samples in the upper tail of one time series at which the other is also in its upper tail, and the lower coefficient, $$\lambda_L$$, is the same for the lower tails.
The value is the difference $$\lambda_U - \lambda_L$$, which lies in \[−1, 1], and is positive when the two time series are jointly extreme more often at the top than at the bottom.

The statistic describes how the dependence of a pair is distributed between its tails, not how strong it is, so it carries the keyword `profile`.
For any dependence that is the same in both tails, as for jointly Gaussian or Student-_t_ time series, the value is zero up to sampling error, whatever the correlation.
It is undirected, uses only the ranks of the samples (so it does not change under any increasing transformation of either time series), and ignores the order of the time points.
Time series shorter than 20 samples (for `q-0-95`) or 10 samples (for `q-0-9`) are not appropriate and give NaN, as does a pair in which ties leave a tail empty.

<details>

<summary>Tail-Dependence Asymmetry Estimators</summary>

* `tailasym_q-0-95`
* `tailasym_q-0-9`

</details>

***
