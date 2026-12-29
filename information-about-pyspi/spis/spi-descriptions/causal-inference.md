---
cover: >-
  https://images.unsplash.com/photo-1545987796-200677ee1011?crop=entropy&cs=srgb&fm=jpg&ixid=M3wxOTcwMjR8MHwxfHNlYXJjaHwyfHxjb25uZWN0aW9uc3xlbnwwfHx8fDE3MTM5MjUyMTZ8MA&ixlib=rb-4.0.3&q=85
coverY: 0
---

# Causal Inference

## Causal Inference SPIs Overview

These statistics aim to establish directed independence from bivariate observations, typically by making assumptions about the underlying model. Some of them follow existing packages:

* Convergent cross-mapping follows the [_Empirical Dynamic Modeling_](https://github.com/SugiharaLab/pyEDM) (pyEDM) package, with whose values ours agree.
* The additive noise model, the conditional distribution similarity fit and regression error-based causal inference follow the [_Causal Discovery Toolbox_](https://github.com/FenTechSolutions/CausalDiscoveryToolbox) (cdt).

Every statistic in this section is directed: in the matrix of values, the row is the source (the candidate cause) and the column is the target (the candidate effect).
The statistics differ in which values count as evidence of an influence.
For `anm`, `cds` and `reci` a lower value is stronger evidence that the row drives the column (they carry the keyword `inverted`), and each description below says how to read the values of the others.

***

> ## Additive Noise Model
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: directed, nonlinear, bivariate, contemporaneous, strength, inverted.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `anm`
>
> _<mark style="color:red;">Key References:</mark>_ [_\[1\]_](https://papers.nips.cc/paper_files/paper/2008/file/f7664060cc52bc6f3d620bcedc94a4b6-Paper.pdf)

Additive noise models are used for hypothesis testing directed nonlinear dependence (or causality) of x → y by making the assumption that the effect variable, y, is a function of a cause variable, x, plus a noise term (that is independent of the cause). In this framework we use the statistic of cdt as our SPI, which is computed by first predicting y from x via a Gaussian process (with a radial basis function kernel), and then computing the normalized HSIC test statistic from the residuals.

If y is a function of x plus independent noise, the residuals are independent of x, so a lower value is stronger evidence that x (the row) drives y (the column).
A pair with a constant time series gives NaN.

<details>

<summary>Additive Noise Model Estimator</summary>

* `anm`

</details>

***

> ## Conditional Distribution Similarity Fit
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: directed, nonlinear, bivariate, contemporaneous, strength, inverted.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `cds`
>
> _<mark style="color:red;">Key References:</mark>_ [_\[1\]_](https://arxiv.org/abs/1601.06680)

The conditional distribution similarity fit is the standard deviation of the conditional probability distribution of y given x, where the distributions are estimated by discretizing the values.

Conditional distributions of similar shape give a low value, which is evidence that x (the row) drives y (the column).
A pair is not appropriate, and gives NaN, when fewer than two bins of x hold more than 12 samples, which is the case for every pair of time series shorter than 26 samples.

<details>

<summary>Conditional Distribution Similarity Fit Estimator</summary>

* `cds`

</details>

***

> ## Conditional Granger Causality
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: directed, linear, multivariate, time-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `cgc`
>
> _<mark style="color:red;">Key References:</mark>_ Geweke (1984), _J. Am. Stat. Assoc._ 79, 907; Barnett & Seth (2014), _J. Neurosci. Methods_ 223, 50; Lütkepohl (2005), _New Introduction to Multiple Time Series Analysis_, Springer

Conditional Granger causality measures how much the past of a source time series improves the prediction of a target time series, beyond what the past of every other time series in the dataset (the target included) already provides.
A vector autoregressive (VAR) model of order _p_ is fitted to all of the processes by ordinary least squares.
For a source x and a target y, the equation of the target is fitted again with all _p_ lags of the source left out, and the value is the log-ratio of the target's residual variances under the two models, in nats:

$$
F_{x \to y} = \ln \frac{\sigma^2_{\mathrm{restricted}}}{\sigma^2_{\mathrm{full}}}.
$$

It is zero when the source's past adds nothing to the prediction of the target, so an indirect path through a third process in the dataset, or a common driver in the dataset, gives a value near zero.
In the matrix of values the row is the source and the column is the target.
The modifier `p` is the model order, either fixed (`p-1`, `p-2`) or chosen by the Bayesian information criterion from the orders up to 10 (`p-bic`).

The value for a pair depends on which other processes are in the dataset.
With no causal link the value is positively biased, by about _p_ divided by the number of samples.
It is on twice the scale of the pairwise Granger causality `gc_gaussian_*`: for a dataset of two processes, `cgc_p-1` is twice `gc_gaussian_k-1_kt-1_l-1_lt-1`.
The order chosen by `p-bic` depends on the data and does not appear in the identifier.
The model has a coefficient for every lag of every process, so the largest order that can be fitted falls as the number of processes grows and as the time series get shorter.

<details>

<summary>Conditional Granger Causality Estimators</summary>

* `cgc_p-1`
* `cgc_p-2`
* `cgc_p-bic`

</details>

***

> ## Convergent Cross-Mapping
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: directed, nonlinear, bivariate, time-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `ccm`
>
> _<mark style="color:red;">Key References:</mark>_ [_\[1\]_](https://www.science.org/doi/10.1126/science.1227079)

The idea behind convergent cross-mapping (CCM) is that there is a causal influence from time series x → y if the Takens time-delay embedding of y can be used to predict the observations of x. The algorithm quantifies the prediction error (in terms of Pearson’s ρ) of time series x from the delay embedding of time series y for increasing library sizes (i.e., time series length being used in the predictions). If, as the library size increases, the correlation converges and is higher in one direction than the other, there is an inferred causal link. The results of CCM are typically represented as two curves; one for each causal direction (x → y and y → x) with the library size on the horizontal axis and the prediction quality (correlation) on the vertical axis. CCM requires an embedding dimension to be set for the delay embedding of each time series, and at a given embedding dimension our values agree with those of the [_pyEDM_ package](https://github.com/SugiharaLab/pyEDM).

We use both fixed embedding dimensions (with dimension 1 and 10, indicated by modifiers `E-1` and `E-10`, respectively) and an inferred embedding dimension from univariate phase-space reconstruction methods (modifier `E-None`). For the inferred dimension, each time series is given the dimension (from 1 to 10) that best predicts it, and a pair uses the larger of its two dimensions in both directions. Given a fixed or inferred embedding dimension, we have an upper and lower bound on the minimum and maximum library size that can be used for computing CCM. We use up to 22 library sizes between this minimum and maximum to generate the CCM curves, each point being the average prediction quality over 100 random libraries of that size. Once the curve (prediction quality as a function of library size) is obtained, we take three summary statistics: its mean (modifier `mean`), its maximum (`max`), and its convergence (`convergence`), which is the prediction quality at the largest library size minus that at the smallest.

In the matrix of values, the entry in the row of x and the column of y is computed from the embedding of y predicting x, which is read as x (the row) driving y (the column), and a higher value is stronger evidence.
Prediction quality that grows with the library size is the criterion for causation in the original method, and a negative `convergence` means that it falls.

A coupling strong enough to synchronise the pair gives high prediction quality from the smallest library on, and so barely converges; when both directions are causal, the stronger one can converge less.
The reading that x drives y holds for deterministic dynamics.
Under stochastic coupling with a delay it can reverse: if x drives y after a delay, the past of x predicts y, and the prediction quality appears in the entry for y driving x.
For such data, compare the `tp` statistic of [lagged convergent cross-mapping](causal-inference.md#lagged-convergent-cross-mapping) in the two directions instead.
The `E-None` estimators, and `ccm_E-10_convergence`, are not appropriate for time series shorter than 41 samples, and `ccm_E-1_convergence` for those shorter than 22; they give NaN.

<details>

<summary>Convergent Cross-Mapping Estimators</summary>

* `ccm_E-None_mean`
* `ccm_E-None_max`
* `ccm_E-1_mean`
* `ccm_E-1_max`
* `ccm_E-10_mean`
* `ccm_E-10_max`
* `ccm_E-None_convergence`
* `ccm_E-1_convergence`
* `ccm_E-10_convergence`

</details>

***

> ## Lagged Convergent Cross-Mapping
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: directed, nonlinear, signed (tp), bivariate, time-dependent, strength/timing.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `lccm`
>
> _<mark style="color:red;">Key Reference:</mark>_ Ye, Deyle, Gilarranz & Sugihara (2015), _Sci. Rep._ 5, 14750

Lagged convergent cross-mapping extends [convergent cross-mapping](causal-inference.md#convergent-cross-mapping) with a cross-map lag: the delay embedding of one time series at time _t_ is used to predict the other time series at time _t_ + Tp.
For each ordered pair, the prediction quality (as for `ccm`, at the largest library size only) is computed for every lag Tp from −_k_ to _k_ samples, where _k_ is given by the modifier `k` (`k-5` is five samples).
The embedding dimension is inferred as for `ccm_E-None_*` (modifier `E-None`).
One of two statistics is returned:

* `tp`: the lag Tp at which the prediction quality is largest, in samples. It is a timing, not a strength, and it is signed.
* `skill`: the largest prediction quality over the lags. It is a strength.

The orientation is that of `ccm`: the entry in the row of x and the column of y uses the embedding of y to predict x.
If x reaches y after a delay of _d_ samples, the embedding of y at time _t_ best predicts x at time _t_ − _d_, so the prediction quality peaks at the negative lag Tp = −_d_.
A negative `tp` is therefore the signature of the row driving the column.
Prediction quality in the non-causal direction comes from generalised synchrony under strong forcing, and peaks at a lag of zero or more.
Lagged CCM thus reads the direction of a coupling from when the prediction quality peaks, which can separate a delayed causal link from synchrony; it does not test convergence.

The magnitude of `tp` estimates the delay only roughly.
For a pair with no coupling the lag of the peak is noise, so read `tp` together with `skill` or with `ccm_*_convergence`.
Under noisy coupling with a delay, the `tp` of the reverse direction is unreliable, and a hidden common driver makes both directions negative, so compare the two entries of a pair (the more negative marks the driving direction) rather than reading the sign of one.
Time series shorter than 41 samples are not appropriate and give NaN.

<details>

<summary>Lagged Convergent Cross-Mapping Estimators</summary>

* `lccm_E-None_k-5_tp`
* `lccm_E-None_k-5_skill`

</details>

***

> ## Liang-Kleeman Information Flow
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: directed, linear, signed, bivariate/multivariate, time-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifiers:</mark>_ `liang`, `liang-cond`
>
> _<mark style="color:red;">Key References:</mark>_ Liang (2014), _Phys. Rev. E_ 90, 052150; Liang (2015), _Phys. Rev. E_ 92, 022126; Liang (2021), _Entropy_ 23, 679

The Liang-Kleeman information flow is the rate at which a source time series transfers information (entropy) to a target time series, estimated under a linear stochastic model of their dynamics.
It is computed in closed form from the covariances of the time series with each other and with the forward difference of the target over `k` samples (`k-1` is one sample).
In the matrix of values the row is the source and the column is the target.

The value is signed.
A positive value means that the source makes the target more uncertain, and a negative value means that it reduces the target's uncertainty (stabilises it).
Within this formalism the flow is zero whenever the dynamics of the target do not depend on the source.

There are two estimators:

* `liang`: the pairwise estimator, which treats each pair of time series on its own.
* `liang-cond`: the multivariate estimator, in which all of the time series in the dataset form the system. Conditioning on the other time series removes indirect flows: in a chain x → y → z, the conditional flow from x to z vanishes, whereas the pairwise flow does not. For a dataset of two processes the two estimators are equal.

and two statistics:

* `rate`: the information flow, in nats per sample.
* `norm`: the relative flow, in \[−1, 1], which is the rate divided by the sum of the magnitudes of all the contributions to the entropy balance of the target (its own dynamics, the flows from its sources, and noise). Its magnitude is the share of the target's entropy budget that is due to the source.

The rate is per sample, so it depends on the sampling interval: for a process sampled every _h_ time units it is about _h_ times the flow per unit of time.
The relative flow is normalised within each target, so its magnitudes in the two directions of a pair are not on one scale.
The values do not change when a time series is rescaled or shifted.
No significance test is applied.
The `liang-cond` estimators need more samples than there are time series, and no time series that is an exact linear combination of the others.

<details>

<summary>Liang-Kleeman Information Flow Estimators</summary>

* `liang_rate_k-1`
* `liang_norm_k-1`

</details>

<details>

<summary>Conditional Liang-Kleeman Information Flow Estimators</summary>

* `liang-cond_rate_k-1`
* `liang-cond_norm_k-1`

</details>

***

> ## Nonlinear Interdependence
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: directed, nonlinear, bivariate, time-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `nli`
>
> _<mark style="color:red;">Key References:</mark>_ Arnhold, Grassberger, Lehnertz & Elger (1999), _Physica D_ 134, 419; Quian Quiroga, Arnhold & Grassberger (2000), _Phys. Rev. E_ 61, 5142; Quian Quiroga, Kraskov, Kreuz & Grassberger (2002), _Phys. Rev. E_ 65, 041903; Chicharro & Andrzejak (2009), _Phys. Rev. E_ 80, 026217

Nonlinear interdependence measures whether close states of one process occur at the same times as close states of another.
Each time series is delay-embedded with dimension `m` and delay `tau` (`m-5_tau-1` gives states of five consecutive samples).
For each time point, the `k` states (`k-5`) nearest to the current state of a process Y are found, and the measure asks whether the states of a process X at those same times are also close to its current state.
States that are close together in time are left out of every comparison.
Three statistics compare the squared distances $$R_n^k(X|Y)$$ from each state of X to its states at the times of Y's nearest neighbours with the squared distances $$R_n(X)$$ from that state to all of its other states, averaged over time points $$n$$:

* `H`: the average of $$\ln\left(R_n(X) / R_n^k(X|Y)\right)$$, in nats.
* `N`: the average of $$\left(R_n(X) - R_n^k(X|Y)\right) / R_n(X)$$, which is at most 1.
* `L`: the same comparison made with the ranks of the distances in place of the distances themselves, which is at most 1.

Each is about zero for independent processes, and higher values mean stronger interdependence.

In the matrix of values, the row is the process X whose distances are measured, and the column is the process Y whose neighbourhoods are mapped onto it.
The value is large when close states of the column process are mapped to close states of the row process, which is read as a coupling from the row to the column (as in convergent cross-mapping).
So the row is the source, and a larger value for (x, y) than for (y, x) points to x driving y.

Both entries of a coupled pair rise, so only the asymmetry between them indicates direction, and it is unreliable when the two processes are close to generalised synchronisation.
The `H` statistic depends on the effective dimension of each process, so its asymmetry can point the wrong way, whereas `L`, which uses only ranks, is the most reliable for direction.
A pair for which `H` would divide by zero, as when repeated values (in quantised data) make states coincide, gives NaN.

<details>

<summary>Nonlinear Interdependence Estimators</summary>

* `nli_L_m-5_tau-1_k-5`
* `nli_N_m-5_tau-1_k-5`
* `nli_H_m-5_tau-1_k-5`
* `nli_L_m-3_tau-1_k-5`

</details>

***

> ## Regression Error-Based Causal Inference
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: directed, nonlinear, bivariate, contemporaneous, strength, inverted.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `reci`
>
> _<mark style="color:red;">Key References:</mark>_ [_\[1\]_](https://proceedings.mlr.press/v84/bloebaum18a/bloebaum18a.pdf)

The regression error-based causal inference method is an estimate of the causal effect of x → y by quantifying the error in a regression of y on x with a monomial (power product) model. In the bivariate case, this statistic is the MSE of the linear regression of the cubic (plus constant) of x with y.

Both time series are first scaled to \[0, 1].
The method infers that x (the row) drives y (the column) when this error is smaller than that of the reverse regression, so a lower value is stronger evidence, read against the value for the reversed pair.

<details>

<summary>Regression Error-Based Causal Inference Estimator</summary>

* `reci`

</details>

***
