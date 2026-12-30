---
cover: >-
  https://images.unsplash.com/photo-1561250056-32d1988f5157?crop=entropy&cs=srgb&fm=jpg&ixid=M3wxOTcwMjR8MHwxfHNlYXJjaHwyfHxkaWdpdHN8ZW58MHx8fHwxNzEzOTI1MzM1fDA&ixlib=rb-4.0.3&q=85
coverY: 0
---

# Information Theory

## Information Theoretic SPIs Overview

The pairwise measures that we employ from information theory are either intended to operate on serially independent observations (e.g., joint entropy and mutual information) or bivariate time series (e.g., transfer entropy and stochastic interaction). Our estimators of differential entropy, mutual information, and transfer entropy, from which many information-theoretic measures are constructed, follow those of the [_Java Information Dynamics Toolkit_](https://github.com/jlizier/jidt) (JIDT), and are implemented in Python, so Java does not need to be installed. A density estimation is required to compute information-theoretic measures, and in this work we use **four** different estimators:

* The Gaussian-distribution model (denoted by modifier `gaussian`) assumes a linear-Gaussian multivariate, where the measure is derived from the cross-covariance matrix.
* Kernel estimation (`kernel`) uses a box kernel method with a specific kernel width, in standard deviations (denoted by the modifier `W-0.5` for a width of 0.5, or `W-0.25` for 0.25).
* The Kozachenko–Leonenko technique (`kozachenko`) is a nearest-neighbour approach that is suitable when measures can only be constructed using entropy or joint entropy (not mutual information).
* The Kraskov–Stögbauer-Grassberger (KSG) technique (`kraskov`) combines nearest-neighbour estimators for mutual information based measures (default of four nearest neighbours, indicated by modifier `NN-4`). The KSG estimator is effectively a combination of multiple Kozachenko estimators that includes techniques to remove a bias that is introduced by taking the difference between two differential entropy estimates.

An alternative approach to using the continuous estimators above would be to discretise each observation (e.g., through binning) and use a discrete estimator; however, discrete estimators are known to be heavily dependent on the discretisation size.

Density estimates for mutual information (and related measures) are biased by the autocorrelation present in individual signals. A common solution to reduce bias in nonlinear estimators (like the KSG technique) is to use dynamic correlation exclusion (also known as a Theiler window), which excludes any data points within a given time window from the density estimate and avoids oversampling. The window size should be large enough to render observations included in the density estimate uncorrelated (sometimes called the “autocorrelation time”); here, we set the window for each pair as twice the sum over lags of the product of the autocorrelation functions of both time series (a heuristic for the autocorrelation time based on Bartlett’s formula), and limit it to a tenth of the number of samples. The `DCE-AUTO` modifier indicates that this Theiler window is used, for the KSG or the kernel estimator.

Every measure in this section is reported in nats.
The entropies are differential entropies, which can be negative.
For the four entropies (`je`, `ce`, `cce` and `xme`) a lower value means that the pair is more strongly dependent, or that the target is more predictable, so they carry the keyword `inverted`.
The Kozachenko–Leonenko estimator is not appropriate for a pair of time series with any repeated value, as in quantised data, and gives NaN.
The KSG estimator breaks repeated values with a tiny fixed jitter, so its values are reproducible.
The KSG estimator, and the kernel estimator with a Theiler window, can fall slightly below zero for independent processes.
For the directed measures, the row of the matrix of values is the source and the column is the target.

***

> ## Causally Conditioned Entropy
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: directed, linear/nonlinear, bivariate, time-dependent, strength, inverted.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `cce`
>
> _<mark style="color:red;">Key References:</mark>_ [_\[1\]_](https://www.research-collection.ethz.ch/handle/20.500.11850/143796)_,_ [_\[2\]_](https://arxiv.org/abs/1002.1446)_,_ [_\[3\]_](https://citeseerx.ist.psu.edu/document?repid=rep1\&type=pdf\&doi=b7782af5fb454ed719f506462d38c7dc80e844a5)

Causally conditioned entropy aims to measure the uncertainty remaining in time series y in the context of the entire (causal) past of both time series x and y. The measure is computed as a sum of conditional entropies (of y given both the past of x and the past of y) with increasing history lengths. The standard assumption is that we consider the entire past of both time series (i.e., there are T−1 conditional entropies in the sum, from 1 to T−1); however, for computational reasons, we restrict the history length to 5 (denoted by the modifier `n-5`). This corresponds to the assumption that the joint process is, at maximum, a 5th-order Markov chain.

In the matrix of values, the column process y is conditioned on the row process x, up to and including the current sample of x.
The measure is an entropy, not a measure of dependence: it is also low for a time series y that is predictable from its own past, and lower means that y is more predictable.
The Gaussian estimator is not appropriate for time series shorter than 15 samples, and gives NaN.

<details>

<summary>Causally Conditioned Entropy Estimators</summary>

* `cce_gaussian_n-5`
* `cce_kozachenko_n-5`

</details>

***

> ## Conditional Entropy
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: directed, nonlinear, bivariate, contemporaneous, strength, inverted.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `ce`
>
> _<mark style="color:red;">Key References:</mark>_ [_\[1\]_](https://www.inference.org.uk/itprnn/book.pdf)

Conditional entropy quantifies the uncertainty over the observations in y in the context of simultaneously observing x.

In the matrix of values the row is x and the column is y, so the value is the uncertainty that remains in the column process once the row process is known, and lower means that the row tells more about the column.
The measure is directed, because the entropy of y given x differs from that of x given y unless the two time series have the same entropy.

<details>

<summary>Conditional Entropy Estimators</summary>

* `ce_kozachenko`
* `ce_kernel_W-0.5`

</details>

***

> ## Cross-Map Entropy
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: directed, linear/nonlinear, bivariate, time-dependent, strength, inverted.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `xme`

Cross-map entropy is the uncertainty in the current value of a target time series y given the recent past of a source time series x, that is, the conditional entropy $$H(y_t \mid x_{t-1}, \ldots, x_{t-k+1})$$.
The modifier `k` sets how much of the source's past is used: `k10` conditions on its previous nine samples, and `k1` on its previous sample alone.
Cross-map entropy has no canonical published definition, and this is the convention that _pyspi_ uses.

In the matrix of values the row is the source x and the column is the target y, and lower means that the past of the row tells more about the column.
The measure does not condition on the target's own past.
The Gaussian estimator with `k10` is not appropriate for time series of 20 samples or fewer, and gives NaN.

<details>

<summary>Cross-Map Entropy Estimators</summary>

* `xme_gaussian_k1`
* `xme_kozachenko_k1`
* `xme_kernel_W-0.5_k1`
* `xme_gaussian_k10`
* `xme_kozachenko_k10`

</details>

***

> ## Directed Information
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: directed, linear/nonlinear, bivariate, time-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `di`
>
> _<mark style="color:red;">Key References:</mark>_ [_\[1\]_](https://www.ce.cit.tum.de/fileadmin/w00cgn/lnt/staff/kramer/Papers/KramerThesis.pdf)_,_ [_\[2\]_](http://www.isiweb.ee.ethz.ch/papers/arch/mass-1990-1.pdf)_,_ [_\[3\]_](https://link.springer.com/book/10.1007/978-3-642-32952-4)

Directed information is a measure of information flow from a source time series x to a target time series y that is related to transfer entropy, but has no time lag between source and target. The directed information can be computed as a difference between the conditional entropy of y given its own past, and causally conditioned entropy. For the same reasons as for causally conditioned entropy, we restrict its computation up to a history length of 5 (denoted by the modifier `n-5`).

The Gaussian estimator computes this difference of entropies, whereas the KSG estimator (`kraskov`) estimates each term of the sum directly, as a conditional mutual information from nearest neighbours.
The Gaussian estimator is not appropriate for time series of 15 samples or fewer, nor the KSG estimator for time series shorter than 10 samples; they give NaN.

<details>

<summary>Directed Information Estimators</summary>

* `di_gaussian_n-5`
* `di_kraskov_NN-4_n-5`

</details>

***

> ## Feature-Based Mutual Information
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: directed, linear, bivariate, time-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `fmi`
>
> _<mark style="color:red;">Key Reference:</mark>_ Nguyen, McMullin, Lizier & Fulcher (2025), _Phys. Rev. Research_ 7, 043283

Feature-based mutual information measures how much a statistical property of the recent past of a source time series `x` tells us about the next value of a target time series `y`.
A window of `w` samples (`w-50` or `w-25`) slides along `x` one sample at a time, and a feature of each window gives a new time series, $$z_x(t)$$.
The value is the mutual information $$I(z_x(t); y(t+1))$$ in nats, for one of two features: the lag-1 autocorrelation (`acf1`) or the standard deviation (`sd`).
It can detect a target that follows a property of the source over timescales too long to embed sample by sample, and the feature says which property that is.
The bundled estimators use the Gaussian estimator, which is linear in the feature but not in the source itself.
The published method scans a larger set of features (which does not include `acf1`) and tests each against surrogates; here, each SPI is the estimate for one feature, with no significance test.

In the matrix of values, the row is the source and the column is the target.
The source is the process whose windowed feature is taken, which need not be the cause: if a slowly varying process sets the autocorrelation of another, the value is large with the modulated process as the source.
The measure does not condition on the target's own past.
Successive windows overlap and the Gaussian estimator does not correct for this, so for independent processes the value is larger the longer the window and the more autocorrelated the target.
Series shorter than 2`w` + 1 samples (101 for `w-50` and 51 for `w-25`) are not appropriate and give NaN.

<details>

<summary>Feature-Based Mutual Information Estimators</summary>

* `fmi_acf1_w-50_gaussian`
* `fmi_sd_w-50_gaussian`
* `fmi_acf1_w-25_gaussian`
* `fmi_sd_w-25_gaussian`

</details>

***

> ## Feature-Pair Mutual Information
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, linear, bivariate, time-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `ffmi`
>
> _<mark style="color:red;">Key Reference:</mark>_ Nguyen, McMullin, Lizier & Fulcher (2025), _Phys. Rev. Research_ 7, 043283 (the measure that this one extends)

Feature-pair mutual information measures whether the same statistical property of two time series varies together over time, even when their values do not.
A window of `w` samples (`w-50` means 50 samples) slides along both series one sample at a time, and a feature of each window gives two new time series, $$z_x(t)$$ and $$z_y(t)$$.
The value is the mutual information $$I(z_x(t); z_y(t))$$ in nats, where the feature is the lag-1 autocorrelation (`acf1`) or the standard deviation (`sd`).
The bundled estimators use the Gaussian estimator, which is linear in the features but not in the series themselves.

This is not a published measure: it extends the idea of feature-based mutual information (`fmi`) to a feature of both processes.
Successive windows overlap and the Gaussian estimator does not correct for this.
A series of _T_ samples holds only about _T_/`w` separate feature values, and unless that number is large, values for independent processes lie above zero and scatter widely.
Series shorter than 2`w` + 1 samples (101 here) are not appropriate and give NaN.

<details>

<summary>Feature-Pair Mutual Information Estimators</summary>

* `ffmi_acf1_w-50_gaussian`
* `ffmi_sd_w-50_gaussian`

</details>

***

> ## Granger Causality
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: directed, linear, bivariate, time-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `gc`
>
> _<mark style="color:red;">Key References</mark>_: [_\[1\]_](https://www.jstor.org/stable/1912791)

Granger causality is obtained by assessing directed dependence of x → y as the predictive power of a bivariate autoregressive model (comprising x and y) over the univariate autoregressive model (with y only). The statistic included in our framework is half of the log-ratio of residual variance for the two models, a variant of Granger causality popularised by Geweke that was later found to be equivalent to transfer entropy with a Gaussian estimator. We compute the time delay and embedding dimension in the same way as transfer entropy, allowing for both fixed and optimised embedding lengths (`k` and `l`) and time delays (`kt` and `lt`), where the optimisation procedure is identical to transfer entropy (here up to a maximum embedding length of 10, `k-max-10`, and a maximum time delay of 2, `tau-max-2`).

<details>

<summary>Granger Causality Estimators</summary>

* `gc_gaussian_MAX-CORR-AIS_k-max-10_tau-max-2`
* `gc_gaussian_k-1_kt-1_l-1_lt-1`

</details>

***

> ## Integrated Information
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, linear, bivariate, time-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `phi`
>
> _<mark style="color:red;">Key References:</mark>_ [_\[1\]_](https://bmcneurosci.biomedcentral.com/articles/10.1186/1471-2202-5-42)_,_ [_\[2\]_](https://www.nature.com/articles/nrn.2016.44)_,_ [_\[3\]_](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004654)_,_ [_\[4\]_](https://www.researchgate.net/publication/3078630_On_information_rates_for_mismatched_decoders)_,_ [_\[5\]_](https://www.pnas.org/doi/full/10.1073/pnas.1603583113)

Integrated information was proposed to capture some aspects of consciousness as part of Integrated Information Theory (IIT). We implement two proxy measures for _IIT 2.0_ from the [PhiToolbox](https://github.com/oizumi-lab/PhiToolbox):

* $$\phi^*$$ is a proxy of integrated information. It is an undirected measure that uses the concept of mismatched decoding in information theory and can be considered as the amount of loss of information due to the disconnection between two variables.
* $$\phi_G$$ is a measure of integrated information derived from information geometry. It is an undirected measure that quantifies the divergence between the actual probability distribution of a system and an approximate probability distribution where influences among elements are statistically disconnected. Here we implement the Gaussian-distribution model.

Both measures compare the present state of the pair with its state one sample earlier (denoted by the modifier `t-1`), and neither is normalised by entropy (denoted by the modifier `norm-0`).

<details>

<summary>Integrated Information Estimators</summary>

* `phi_star_t-1_norm-0`
* `phi_Geo_t-1_norm-0`

</details>

***

> ## Joint Entropy
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, nonlinear, bivariate, contemporaneous, strength, inverted.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `je`
>
> _<mark style="color:red;">Key References</mark>:_ [_\[1\]_](https://www.inference.org.uk/itprnn/book.pdf)

The joint entropy quantifies the uncertainty over the paired observations.

For given distributions of the two time series, it is lower when the pair is more dependent.

<details>

<summary>Joint Entropy Estimators</summary>

* `je_kozachenko`
* `je_kernel_W-0.5`

</details>

***

> ## Mutual Information
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, linear/nonlinear, bivariate, contemporaneous, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `mi`
>
> _<mark style="color:red;">Key References</mark>:_ [_\[1\]_](https://www.inference.org.uk/itprnn/book.pdf)

Mutual information is an undirected measure of the (potentially nonlinear) dependence between paired observations of x and y.

With the Gaussian estimator it is $$-\frac{1}{2}\ln(1 - r^2)$$, where $$r$$ is Pearson's correlation coefficient, so that estimator measures linear dependence only.
The kernel estimator does not count a sample among its own neighbours.

<details>

<summary>Mutual Information Estimators</summary>

* `mi_gaussian`
* `mi_kraskov_NN-4`
* `mi_kraskov_NN-4_DCE-AUTO`
* `mi_kernel_W-0.25`
* `mi_kernel_W-0.25_DCE-AUTO`

</details>

***

> ## Stochastic Interaction
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, linear/nonlinear, bivariate, time-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `si`
>
> _<mark style="color:red;">Key References</mark>_: [_\[1\]_](https://www.mdpi.com/1099-4300/17/4/2432)_,_ [_\[2\]_](https://www.sciencedirect.com/science/article/abs/pii/S0925231202007324)

Stochastic interaction is a measure of integrated information between two processes in the context of their own past. It is quantified by the difference between the joint entropy of the bivariate process and the individual entropies of each univariate process. Both entropies are measured in context of (conditioned on) the history of the processes; we restrict this history to be only one-step, assuming a first-order Markov process.

The kernel estimator is positively biased for short time series, so compare its values between pairs of the same dataset rather than reading their absolute level.

<details>

<summary>Stochastic Interaction Estimators</summary>

* `si_gaussian_k-1`
* `si_kozachenko_k-1`
* `si_kernel_W-0.5_k-1`

</details>

***

> ## Time-lagged Mutual Information
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: directed, linear/nonlinear, bivariate, time-dependent, strength/timing.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `tlmi`
>
> _<mark style="color:red;">Key References</mark>_: [_\[1\]_](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.85.461); for the scan over lags, Vastano & Swinney (1988), _Phys. Rev. Lett._ 60, 1773

Time-lagged mutual information is a directed measure of the dependence between time series `x` and a time-lagged instance of the series `y`. We include statistics for lag-one mutual information, and two that scan the lags from 1 to 10 samples (modifier `L-10`), giving the following estimators:

<details>

<summary>Time-lagged Mutual Information Estimators</summary>

* `tlmi_gaussian`
* `tlmi_kraskov_NN-4`
* `tlmi_kraskov_NN-4_DCE-AUTO`
* `tlmi_kernel_W-0.25`
* `tlmi_kernel_W-0.25_DCE-AUTO`
* `tlmi_peak_L-10_kraskov_NN-4_DCE-AUTO`
* `tlmi_lag_L-10_kraskov_NN-4`

</details>

The source `x` is on the row and the target `y`, taken later, is on the column.
For the estimators without `L-10`, the lag is fixed at one sample, so coupling that acts only at a longer lag is seen only through the autocorrelation of the source.

For the scan, the mutual information from `x` to `y` is estimated at each lag $$l = 1, \dots, 10$$, always on the same number of sample pairs, and one of two summaries is returned:

* `peak`: the largest mutual information over the lags, in nats. This is a strength.
* `lag`: the lag at which the mutual information is largest, in samples (the shortest such lag if there is an exact tie). This is a timing, not a strength, and is always positive because the row is the source.

The peak is the largest of ten estimates, so for independent processes it lies above the estimate at any one lag, and more so for autocorrelated series; the lag is then spread over the whole scan.
None of these statistics conditions on the target's own past, so a common driver that reaches `x` before `y` also raises the value.

***

> ## Transfer Entropy
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: directed, nonlinear, bivariate, time-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `te`
>
> _<mark style="color:red;">Key References:</mark>_ [_\[1\]_](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.85.461)

Transfer entropy is a measure of information transfer from a source time series `x` to a target time series `y`, based on the Takens time-delay embedding. Delay embeddings capture the relevant history of a time series that can be used as a predictor of its future and are constructed from an embedding length and a time delay. The embedding lengths are denoted by modifier’s `l` and `k` for the source, `x`, and target, `y`, respectively; the time delay is denoted `lt` and `kt` for time series `x` and `y`. The embedding parameters can be obtained in a number of ways, so long as their product is (significantly) less than the number of observations. We compute transfer entropy for both fixed and optimised embedding parameters. The fixed parameters are minimal values, i.e., typically with a fixed target embedding length of 1 (denoted by `k-1`) or 2 (denoted by `k-2`).

The optimised parameters are inferred by choosing the embedding parameters (up to a maximum embedding length of 10, denoted by `k-max-10`, and maximum time delay of 4, `tau-max-4`) that maximise a univariate information-theoretic measure known as active information storage (denoted by `MAX-CORR-AIS`). Note that there is no inclusion of the Gaussian estimator for transfer entropy, since this is equivalent to Granger causality. We also include a symbolic estimator for transfer entropy (denoted by the modifier `symbolic`), which replaces both time series by the ordinal patterns of three consecutive samples (`k-3`).

With a source history of one sample, the source enters only at a lag of one sample, so coupling at a longer lag from a weakly autocorrelated source is missed.
The optimised embeddings share this limit, because they choose the source embedding from the source's own active information storage, which stays short for such a source.

<details>

<summary>Transfer Entropy Estimators</summary>

* `te_kraskov_NN-4_MAX-CORR-AIS_k-max-10_tau-max-4`
* `te_kraskov_NN-4_DCE-AUTO_MAX-CORR-AIS_k-max-10_tau-max-4`
* `te_kraskov_NN-4_DCE-AUTO_k-2_kt-1_l-1_lt-1`
* `te_kraskov_NN-4_DCE-AUTO_k-1_kt-1_l-1_lt-1`
* `te_kraskov_NN-4_k-1_kt-1_l-1_lt-1`
* `te_kernel_W-0.25_k-1`
* `te_kernel_W-0.25_DCE-AUTO_k-1`
* `te_symbolic_k-3`

</details>

***
