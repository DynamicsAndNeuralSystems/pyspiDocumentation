---
description: >-
  Spectral SPIs are computed in the frequency or time-frequency domain, using
  either Fourier or wavelet transformations to derive spectral matrices.
cover: >-
  https://images.unsplash.com/photo-1609669371960-f5f046c8e9e2?crop=entropy&cs=srgb&fm=jpg&ixid=M3wxOTcwMjR8MHwxfHNlYXJjaHwxfHxmcmVxdWVuY3l8ZW58MHx8fHwxNzAyNjAyMTg2fDA&ixlib=rb-4.0.3&q=85
coverY: 0
---

# Spectral

## Spectral SPIs Overview

Spectral SPIs are computed in the frequency or time-frequency domain, using either Fourier or wavelet transformations to derive spectral matrices. Unless otherwise stated, the frequency-domain (i.e., Fourier-based) measures are computed using the [_Spectral Connectivity Toolbox_](https://github.com/Eden-Kramer-Lab/spectral_connectivity). Each measure is based on the cross- and power-spectral densities at a given frequency and sampling rate, which is estimated via the multitaper technique. The pairwise directed measures (directed coherence and nonparametric spectral Granger causality) are non-parametrically estimated through spectral matrix factorisation, whereas parametric spectral Granger causality and the conditional measures are computed from a fitted vector autoregressive (VAR) model. Moreover, the phase slope index is both computed in the frequency domain (via Fourier transformation) and the time-frequency domain (via Morlet transformation). For more detail on the calculation, limitations, or interpretation of each of the following measures, see the review by Bastos and Schoffelen.

Most methods in this literature category return a discrete set of values across a given frequency range. Specifically, there is one value per frequency bin, f, for a given sampling frequency, fs. In order to compare processes with very different timescales in this work (e.g., economic time series sampled daily, or neural activity sampled at millisecond scale), we consider the time step, ∆t (s), between successive measurements of a time series to be rescaled by a timescale, ts, appropriate for the process of interest, yielding a dimensionless time step, ∆t ̃ = ∆t/ts. Accordingly, we assume a sampling frequency fs = 1 throughout (denoted by modifier fs-1), so that frequencies are in cycles per sample and the Nyquist frequency, fs/2, is 0.5. The multitaper estimates use the whole recording, so their frequency bins are those of its Fourier transform. In order to obtain SPIs, we take the mean (denoted by modifier mean) and, for some measures, the maximum (max) values of each measure over three ranges of the spectrum with corresponding modifiers, outlined below:

* `fmin-0_fmax-0-5:` the full-frequency range, f ∈ \[0, fs/2]
* `fmin-0_fmax-0-25:` the lower frequencies, f ∈ \[0, fs/4]
* `fmin-0-25_fmax-0-5:`the higher frequencies, f ∈ \[fs/4, fs/2].

The measures of phase leave out the bins at zero frequency and at the Nyquist frequency, where the cross-spectrum of two real signals has no phase.
The page on [frequency bands](../../../installing-and-using-pyspi/usage/advanced-usage/frequency-bands.md) explains how to compute these measures in a band given in Hz.

Four of the measures below (`cpdc`, `cgpdc`, `cddtf` and `pcohmag`) are conditional.
They are read off one VAR model fitted by ordinary least squares to all of the processes in the dataset, the same model that [conditional Granger causality](causal-inference.md#conditional-granger-causality) uses, with its order chosen by the Bayesian information criterion (denoted by the modifier `p-bic`).
The value for a pair therefore accounts for every other process, and depends on which processes are in the dataset.
Their spectra are evaluated at 256 frequencies evenly spaced from 0 to 0.5 cycles per sample, and each SPI is the mean over one of the three ranges above.
These measures take no sampling frequency, so their identifiers have no `fs` modifier.

For the directed measures, the row of the matrix of values is the source and the column is the target.

***

> ## Coherence Magnitude
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, linear, bivariate, frequency-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `cohmag`
>
> _<mark style="color:red;">Key References:</mark>_ [_\[1\]_](https://pubmed.ncbi.nlm.nih.gov/17071228/)_,_ [_\[2\]_](https://pubmed.ncbi.nlm.nih.gov/26778976/)

The coherence (also known as coherence magnitude and ordinary coherence or coherence coefficient) is an undirected frequency-dependent measure of linear association between time series x and y. Mathematically, it is the frequency domain equivalent of the squared time-domain cross correlation. We compute mean (denoted by mean) and maximum (max) summary statistics of the coherence for the three frequency ranges.

The value is the magnitude-squared coherence, which lies in \[0, 1].

<details>

<summary>Coherence Magnitude Estimators</summary>

* `cohmag_multitaper_mean_fs-1_fmin-0_fmax-0-5`
* `cohmag_multitaper_mean_fs-1_fmin-0_fmax-0-25`
* `cohmag_multitaper_mean_fs-1_fmin-0-25_fmax-0-5`
* `cohmag_multitaper_max_fs-1_fmin-0_fmax-0-5`
* `cohmag_multitaper_max_fs-1_fmin-0_fmax-0-25`
* `cohmag_multitaper_max_fs-1_fmin-0-25_fmax-0-5`

</details>

***

> ## Coherence Phase
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: antisymmetric, linear, signed, bivariate, frequency-dependent, timing.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `phase`
>
> _<mark style="color:red;">Key References:</mark>_ [_\[1\]_](https://pubmed.ncbi.nlm.nih.gov/26778976/)

By omitting the magnitude operator of the coherence, we obtain the complex-valued coherency, where the phase-difference angle (which we refer to as the coherence phase) has been used to infer a time-delayed dependence between two signals. We compute the mean coherence phase over each of the three frequency ranges.

The mean is a circular mean, in which the phases are averaged as unit vectors, and is in radians.
It is a timing, not a strength.
The value is antisymmetric (the value for the reversed pair is its negative), and positive means that the row process leads the column process.
No maximum is included, because the maximum of an angle depends on where the angle is taken to wrap.
A delay makes the phase grow with frequency, so over a range of frequencies wide enough for the phase to wrap, the mean loses the lead or lag.
The value is NaN when the unit vectors cancel, or when their mean points to exactly half a cycle, which has no sign.

<details>

<summary>Coherence Phase Estimators</summary>

* `phase_multitaper_mean_fs-1_fmin-0_fmax-0-5`
* `phase_multitaper_mean_fs-1_fmin-0_fmax-0-25`
* `phase_multitaper_mean_fs-1_fmin-0-25_fmax-0-5`

</details>

***

> ## Conditional Direct Directed Transfer Function
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: directed, linear, multivariate, frequency-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `cddtf`
>
> _<mark style="color:red;">Key Reference:</mark>_ Korzeniewska, Mańczak, Kamiński, Blinowska & Kasicki (2003), _J. Neurosci. Methods_ 125, 195

The direct directed transfer function (dDTF) measures the direct influence of a source on a target at each frequency, among all of the processes in the dataset.
It is the product of two quantities read off the VAR model of all of the processes (see the overview above).
The first is the full-frequency directed transfer function from the source to the target: the magnitude of the model's transfer function from the source to the target, normalised by the target's inflow from every process over all frequencies.
The second is the [partial coherence](spectral.md#partial-coherence) of the source and the target given every other process.
The second factor removes a link that passes only through other processes, for which the value is near zero.

The value lies in \[0, 1], and in the matrix of values the row is the source and the column is the target.
Because the transfer function is normalised over the whole grid of frequencies, the values are comparable only between SPIs computed on the same grid.

<details>

<summary>Conditional Direct Directed Transfer Function Estimators</summary>

* `cddtf_p-bic_mean_fmin-0_fmax-0-5`
* `cddtf_p-bic_mean_fmin-0_fmax-0-25`
* `cddtf_p-bic_mean_fmin-0-25_fmax-0-5`

</details>

***

> ## Conditional Partial Directed Coherence
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: directed, linear, multivariate, frequency-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifiers:</mark>_ `cpdc`, `cgpdc`
>
> _<mark style="color:red;">Key References:</mark>_ Baccalá & Sameshima (2001), _Biol. Cybern._ 84, 463; Baccalá, Sameshima & Takahashi (2007), _15th Int. Conf. Digital Signal Processing_, 163

The partial directed coherence (PDC) is the share of a source's outflow that goes directly to a target at each frequency, among all of the processes in the dataset.
With $$A_k$$ the matrices of lag-$$k$$ coefficients of the VAR model of all of the processes (see the overview above), and $$\bar{A}(f) = I - \sum_k A_k e^{-2\pi i f k}$$, the PDC from a source $$j$$ to a target $$i$$ is

$$
|\pi_{ij}(f)|^2 = \frac{|\bar{A}_{ij}(f)|^2}{\sum_k |\bar{A}_{kj}(f)|^2}.
$$

The shares of a source over all targets, itself included, sum to 1 at every frequency.
The value is zero at every frequency exactly when the model of the target has no lag of the source, which is also when conditional Granger causality is zero.
The generalised partial directed coherence (`cgpdc`) weights each target in this ratio by the inverse of its innovation variance, so that it does not change when any one time series is rescaled.

Both lie in \[0, 1], and in the matrix of values the row is the source and the column is the target.

<details>

<summary>Conditional Partial Directed Coherence Estimators</summary>

* `cpdc_p-bic_mean_fmin-0_fmax-0-5`
* `cpdc_p-bic_mean_fmin-0_fmax-0-25`
* `cpdc_p-bic_mean_fmin-0-25_fmax-0-5`

</details>

<details>

<summary>Conditional Generalised Partial Directed Coherence Estimators</summary>

* `cgpdc_p-bic_mean_fmin-0_fmax-0-5`
* `cgpdc_p-bic_mean_fmin-0_fmax-0-25`
* `cgpdc_p-bic_mean_fmin-0-25_fmax-0-5`

</details>

***

> ## Directed Coherence
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: directed, linear, bivariate, frequency-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `dcoh`
>
> _<mark style="color:red;">Key References:</mark>_ [_\[1\]_](https://www.lcs.poli.usp.br/~baccala/pdc/papers/asp.pdf)

The directed coherence is obtained from the inflow of x → y using the spectral transfer matrix, normalised by their noise covariance.

The value lies in \[0, 1], and in the matrix of values the row is the source and the column is the target.
Each pair is modelled on its own, so the measure is not conditioned on the other processes in the dataset.
A pair of linearly dependent time series, such as a time series and a rescaled copy of it, has no spectral factorisation and gives NaN.

<details>

<summary>Directed Coherence Estimators</summary>

* `dcoh_multitaper_mean_fs-1_fmin-0_fmax-0-5`
* `dcoh_multitaper_mean_fs-1_fmin-0_fmax-0-25`
* `dcoh_multitaper_mean_fs-1_fmin-0-25_fmax-0-5`
* `dcoh_multitaper_max_fs-1_fmin-0_fmax-0-5`
* `dcoh_multitaper_max_fs-1_fmin-0_fmax-0-25`
* `dcoh_multitaper_max_fs-1_fmin-0-25_fmax-0-5`

</details>

***

> ## Imaginary Coherence
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, linear, bivariate, frequency-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `icoh`
>
> _<mark style="color:red;">Key References:</mark>_ [_\[1\]_](https://pubmed.ncbi.nlm.nih.gov/26778976/)_,_ [_\[2\]_](https://pubmed.ncbi.nlm.nih.gov/15351371/)

The imaginary part of the complex-valued coherency (referred to as imaginary coherence) is argued as a means to obtain the coherence exclusively caused by a time delay (i.e., by removing instantaneous interactions that are present in the real axis). We compute the imaginary coherence for the three typical frequency ranges and two summary statistics.

The value is the magnitude of the imaginary part, in \[0, 1], so the sign that says which process leads is not kept.

<details>

<summary>Imaginary Coherence Estimators</summary>

* `icoh_multitaper_mean_fs-1_fmin-0_fmax-0-5`
* `icoh_multitaper_mean_fs-1_fmin-0_fmax-0-25`
* `icoh_multitaper_mean_fs-1_fmin-0-25_fmax-0-5`
* `icoh_multitaper_max_fs-1_fmin-0_fmax-0-5`
* `icoh_multitaper_max_fs-1_fmin-0_fmax-0-25`
* `icoh_multitaper_max_fs-1_fmin-0-25_fmax-0-5`

</details>

***

> ## Partial Coherence
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, linear, multivariate, frequency-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `pcohmag`
>
> _<mark style="color:red;">Key Reference:</mark>_ Dahlhaus (2000), _Metrika_ 51, 157

The partial coherence is the squared coherence between two time series after the linear influence of every other time series in the dataset, at all lags, has been removed from both.
It is computed from the inverse $$Q(f)$$ of the spectral matrix of the VAR model of all of the processes (see the overview above), as

$$
\frac{|Q_{ij}(f)|^2}{Q_{ii}(f)\, Q_{jj}(f)}.
$$

The value lies in \[0, 1] and is undirected.
It is zero at every frequency exactly when the two processes are conditionally independent given the others.

<details>

<summary>Partial Coherence Estimators</summary>

* `pcohmag_p-bic_mean_fmin-0_fmax-0-5`
* `pcohmag_p-bic_mean_fmin-0_fmax-0-25`
* `pcohmag_p-bic_mean_fmin-0-25_fmax-0-5`

</details>

***

> ## Phase-Amplitude Coupling
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: directed, nonlinear, bivariate, frequency-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `pac`
>
> _<mark style="color:red;">Key References:</mark>_ Tort, Komorowski, Eichenbaum & Kopell (2010), _J. Neurophysiol._ 104, 1195; Canolty et al. (2006), _Science_ 313, 1626; Kramer, Tort & Kopell (2008), _J. Neurosci. Methods_ 170, 352; Aru et al. (2015), _Curr. Opin. Neurobiol._ 31, 51

Phase-amplitude coupling measures how strongly the amplitude of the fast fluctuations of one time series is modulated by the phase of the slow fluctuations of another.
The source is band-pass filtered in a low band (the modifier `p`, where `p-0-01-0-05` is 0.01 to 0.05 cycles per sample) and its phase is taken from the Hilbert transform.
The target is filtered in a higher band (the modifier `a`) and its amplitude envelope is taken in the same way.
The modulation index (`mi`) divides the phase of the source into 18 bins, takes the mean amplitude of the target in each bin, and measures how far this distribution of amplitude over phase is from uniform, as a Kullback-Leibler divergence divided by its largest possible value, so that it lies in \[0, 1].
The modifier `excess` means that the mean of the index over 100 surrogates is subtracted, where each surrogate shifts the envelope of the target in time by a random amount.
The value is then about zero for independent processes, and a negative value is noise, not an opposite relationship.

In the matrix of values the row is the process that provides the phase and the column is the process whose amplitude is modulated.
This direction is a role, not an order in time, so a larger value in one direction than in the other does not by itself mean that the row drives the column.
Frequencies are in cycles per sample, and the amplitude band must be wide enough to hold the modulation, that is, at least twice as wide as the upper edge of the phase band.

Sharp, non-sinusoidal waveforms give coupling that is spurious, because their harmonics are locked to their own fundamental, and no normalisation removes it.
The surrogates fail for a strictly periodic source.
Samples affected by the filters are discarded at each end of the recording (200 samples at each end for the first pair of bands, or a quarter of the recording at each end if it is too short for that).
A time series of 27 samples or fewer, or one too short for the phase of the source to reach every bin, is not appropriate and gives NaN.

<details>

<summary>Phase-Amplitude Coupling Estimators</summary>

* `pac_mi_excess_p-0-01-0-05_a-0-15-0-4`
* `pac_mi_excess_p-0-05-0-1_a-0-2-0-45`

</details>

***

> ## Phase-Aligned Correlation
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, linear, bivariate, frequency-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `phasealigned`
>
> _<mark style="color:red;">Key Reference:</mark>_ Welch (1967), _IEEE Trans. Audio Electroacoust._ 15, 70

The phase-aligned correlation is the largest correlation at zero lag that could be reached by shifting the phase of one time series by any amount at each frequency, without changing its amplitude at any frequency.
It is computed from the cross-spectrum $$S_{xy}(f)$$ and the power spectra of the two time series as

$$
P = \frac{\sum_f |S_{xy}(f)|}{\sqrt{\sum_f S_{xx}(f) \sum_f S_{yy}(f)}},
$$

and lies in \[0, 1].
The spectra are estimated by Welch's method (denoted by `welch`), in which the recording is cut into segments that overlap by half.
With `nperseg-auto`, the segment length is the largest power of two that is no more than an eighth of the series length, between 8 and 256 samples.

Pearson's correlation coefficient is never larger than the maximum of the cross-correlation function over lags, which in turn is never larger than the phase-aligned correlation.
For a pure delay the last two are equal, so a phase-aligned correlation above the maximum of the cross-correlation function indicates a delay that depends on frequency.
The statistic is also a mean of the coherence magnitude weighted by power, whereas `cohmag` is an unweighted mean of the squared coherence.

The value is not zero for independent time series: averaging _K_ segments leaves a floor of about $$\sqrt{\pi / (4K)}$$, where _K_ is between 15 and 31 for time series of 64 to 2047 samples.
A time series shorter than 20 samples is not appropriate and gives NaN.

<details>

<summary>Phase-Aligned Correlation Estimator</summary>

* `phasealigned_welch_nperseg-auto`

</details>

***

> ## Phase Lag Index
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected/antisymmetric, linear, signed (pli and wpli), bivariate, frequency-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifiers:</mark>_ `pli`, `wpli`, `dspli`, `dswpli`
>
> _<mark style="color:red;">Key References:</mark>_ [_\[1\]_](https://pubmed.ncbi.nlm.nih.gov/17266107/)

The phase lag index (PLI) measures phase synchronisation by averaging the sign of the (per taper) phase difference. In addition to computing the phase lag index (`pli`) for the frequency domain, we include weighted variations that make the measure more robust against electrophysical artifacts (namely, field spread), noise, and sample-size bias by weighting components based on the imaginary coherence: the weighted phase lag index (`wpli`), the debiased squared phase lag index (`dspli`), and the debiased squared weighted phase lag index (`dswpli`).

We compute the mean of each index over the three frequency ranges.
The `pli` and `wpli` indices are signed, in \[−1, 1]: they are not the absolute value that is often reported.
They are antisymmetric (the value for the reversed pair is its negative), and positive means that the row process leads the column process.
The debiased squared indices discard the sign, are undirected, and can be slightly negative.

A delay makes the phase difference grow with frequency.
Where it passes half a cycle within the range of frequencies, the signs at different frequencies cancel, so the mean of `pli` or `wpli` can fall, change sign or vanish as the delay grows.
The debiased squared indices avoid this, at the cost of the direction.

<details>

<summary>Phase Lag Index Estimators</summary>

* `pli_multitaper_mean_fs-1_fmin-0_fmax-0-5`
* `pli_multitaper_mean_fs-1_fmin-0_fmax-0-25`
* `pli_multitaper_mean_fs-1_fmin-0-25_fmax-0-5`

</details>

<details>

<summary>Weighted Phase Lag Index Estimators</summary>

* `wpli_multitaper_mean_fs-1_fmin-0_fmax-0-5`
* `wpli_multitaper_mean_fs-1_fmin-0_fmax-0-25`
* `wpli_multitaper_mean_fs-1_fmin-0-25_fmax-0-5`

</details>

<details>

<summary>Debiased Squared Phase Lag Index Estimators</summary>

* `dspli_multitaper_mean_fs-1_fmin-0_fmax-0-5`
* `dspli_multitaper_mean_fs-1_fmin-0_fmax-0-25`
* `dspli_multitaper_mean_fs-1_fmin-0-25_fmax-0-5`

</details>

<details>

<summary>Debiased Squared Weighted Phase Lag Index Estimators</summary>

* `dswpli_multitaper_mean_fs-1_fmin-0_fmax-0-5`
* `dswpli_multitaper_mean_fs-1_fmin-0_fmax-0-25`
* `dswpli_multitaper_mean_fs-1_fmin-0-25_fmax-0-5`

</details>

***

> ## Phase Locking Value
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, linear, bivariate, frequency-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `plv`
>
> _<mark style="color:red;">Key References</mark>_: [_\[1\]_](https://pubmed.ncbi.nlm.nih.gov/10619414/)

The phase locking value (PLV) is computed using the same formula as coherence, however applied to the amplitude-normalised Fourier transformed signals (i.e., normalised by individual tapers), which is argued to make it a more robust measure of phase synchronisation than the coherence measures presented earlier. We compute the PLV for the three typical frequency ranges and two summary statistics.

The value lies in \[0, 1].
For a single recording the average runs over the tapers, and with few tapers the value is biased upward for independent processes.

<details>

<summary>Phase Locking Value Estimators</summary>

* `plv_multitaper_mean_fs-1_fmin-0_fmax-0-5`
* `plv_multitaper_mean_fs-1_fmin-0_fmax-0-25`
* `plv_multitaper_mean_fs-1_fmin-0-25_fmax-0-5`
* `plv_multitaper_max_fs-1_fmin-0_fmax-0-5`
* `plv_multitaper_max_fs-1_fmin-0_fmax-0-25`
* `plv_multitaper_max_fs-1_fmin-0-25_fmax-0-5`

</details>

***

> ## Phase Slope Index
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: antisymmetric, linear, signed, bivariate, frequency-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `psi`
>
> _<mark style="color:red;">Key References</mark>_:[ _\[1\]_](https://pubmed.ncbi.nlm.nih.gov/18643502/)

The phase slope index (PSI) is a directed measure of information flow computed using the complex-valued coherency. Specifically, the phase slope index evaluates the consistency of the changes in phase differences across a pre-specified frequency range, weighted by the coherence. It is computed in the frequency domain (denoted by `multitaper`) and, using the [_MNE-Connectivity_](https://github.com/mne-tools/mne-connectivity) package, in the time-frequency domain (denoted by modifier `wavelet`). The time-frequency decomposition is given by a Morlet wavelet, with spectral densities indexed by a time-frequency tuple, given a sampling rate and number of cycles. To obtain a statistic in the time-frequency domain, we take the average (denoted by the mean modifier) PSI across all time points. We use the same pre-specified frequency ranges as outlined at the beginning of this section (i.e., low, high or full), giving three frequency-domain measures and three time-frequency domain measures.

Both forms are antisymmetric (the value for the reversed pair is its negative), and positive means that the row process leads the column process.

The frequency-domain index is not normalised, because the published normalisation needs several epochs, which a single recording does not provide.
Its sign is right only for short lags, below about $$1.25\sqrt{T}$$ samples for a time series of _T_ samples (19 samples at _T_ = 250, 39 at 1000, and 79 at 4000).
Between that limit and twice it the index has the opposite sign, so that a process that leads by such a lag reads as following, and beyond twice the limit the index is small and its sign alternates.
It is not appropriate, and gives NaN, for time series shorter than 24 samples over the full range of frequencies, or 48 samples over either half.

In the time-frequency index, the coherency of a single recording has a magnitude of one at every time point, so the phase differences are not weighted by the coherence: the value is the time average of the instantaneous phase slope across ten wavelet frequencies.
Its sign reverses for a delay longer than about nine samples over the full range of frequencies, and its value is not proportional to the delay.

<details>

<summary>Phase Slope Index Estimators</summary>

* `psi_multitaper_mean_fs-1_fmin-0_fmax-0-5`
* `psi_multitaper_mean_fs-1_fmin-0_fmax-0-25`
* `psi_multitaper_mean_fs-1_fmin-0-25_fmax-0-5`
* `psi_wavelet_mean_fs-1_fmin-0_fmax-0-5_mean`
* `psi_wavelet_mean_fs-1_fmin-0_fmax-0-25_mean`
* `psi_wavelet_mean_fs-1_fmin-0-25_fmax-0-5_mean`

</details>

***

> ## Spectral Granger Causality
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: directed, linear, bivariate, frequency-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `sgc`
>
> _<mark style="color:red;">Key References</mark>_: [_\[1\]_](https://www.jstor.org/stable/1912791)_,_ [_\[2\]_](https://www.jstor.org/stable/2287238)_,_ [_\[3\]_](https://pubmed.ncbi.nlm.nih.gov/18394927/)_,_ [_\[4\]_](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.100.018701)

Spectral Granger causality is the frequency domain equivalent to Granger causality, computed via the spectral transfer matrix and noise covariance that are estimated using either a parametric (VAR model) approach or nonparametric (spectral factorisation) approach. We implement the nonparametric form from the [_Spectral Connectivity Toolbox_](https://github.com/Eden-Kramer-Lab/spectral_connectivity) and the parametric form with [_NiTime_](https://github.com/nipy/nitime/)_._ The VAR model is estimated from the Yule-Walker equations using the same order for both processes, where the order is either inferred (denoted by modifier `order-None`) or fixed. We infer a VAR model order from the Bayesian information criterion (with a maximum order of 50), as well as choosing fixed orders of one (denoted by `order-1`) and 20 (`order-20`). The combination of parametric and nonparametric approaches, with each autoregressive order, frequency range and summary statistic, gives 24 estimators.

Spectral Granger causality is not defined at zero frequency, so a range of frequencies that would start at zero starts just above it, at $$10^{-5}$$ cycles per sample, which the identifier names (`fmin-1e-05`).
In the matrix of values the row is the source and the column is the target.
Each pair is modelled on its own, so the measure is not conditioned on the other processes in the dataset.
The parametric estimators are not appropriate for time series shorter than 20 samples (61 samples for `order-20`), and give NaN.
A pair of linearly dependent time series, such as a time series and a rescaled copy of it, has no spectral factorisation or VAR model and gives NaN.

<details>

<summary>Spectral Granger Causality Estimators</summary>

* `sgc_nonparametric_mean_fs-1_fmin-1e-05_fmax-0-5`
* `sgc_nonparametric_mean_fs-1_fmin-1e-05_fmax-0-25`
* `sgc_nonparametric_mean_fs-1_fmin-0-25_fmax-0-5`
* `sgc_nonparametric_max_fs-1_fmin-1e-05_fmax-0-5`
* `sgc_nonparametric_max_fs-1_fmin-1e-05_fmax-0-25`
* `sgc_nonparametric_max_fs-1_fmin-0-25_fmax-0-5`
* `sgc_parametric_mean_fs-1_fmin-1e-05_fmax-0-5_order-None`
* `sgc_parametric_mean_fs-1_fmin-1e-05_fmax-0-25_order-None`
* `sgc_parametric_mean_fs-1_fmin-0-25_fmax-0-5_order-None`
* `sgc_parametric_mean_fs-1_fmin-1e-05_fmax-0-5_order-1`
* `sgc_parametric_mean_fs-1_fmin-1e-05_fmax-0-25_order-1`
* `sgc_parametric_mean_fs-1_fmin-0-25_fmax-0-5_order-1`
* `sgc_parametric_mean_fs-1_fmin-1e-05_fmax-0-5_order-20`
* `sgc_parametric_mean_fs-1_fmin-1e-05_fmax-0-25_order-20`
* `sgc_parametric_mean_fs-1_fmin-0-25_fmax-0-5_order-20`
* `sgc_parametric_max_fs-1_fmin-1e-05_fmax-0-5_order-None`
* `sgc_parametric_max_fs-1_fmin-1e-05_fmax-0-25_order-None`
* `sgc_parametric_max_fs-1_fmin-0-25_fmax-0-5_order-None`
* `sgc_parametric_max_fs-1_fmin-1e-05_fmax-0-5_order-1`
* `sgc_parametric_max_fs-1_fmin-1e-05_fmax-0-25_order-1`
* `sgc_parametric_max_fs-1_fmin-0-25_fmax-0-5_order-1`
* `sgc_parametric_max_fs-1_fmin-1e-05_fmax-0-5_order-20`
* `sgc_parametric_max_fs-1_fmin-1e-05_fmax-0-25_order-20`
* `sgc_parametric_max_fs-1_fmin-0-25_fmax-0-5_order-20`

</details>

***

> ## Spectrally Weighted Phase Consistency
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, linear, bivariate, frequency-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `ppc`
>
> _<mark style="color:red;">Key Reference:</mark>_ Vinck, van Wingerden, Womelsdorf, Fries & Pennartz (2010), _NeuroImage_ 51, 112

The pairwise phase consistency measures phase synchronisation as the average cosine of the difference between two observations of the phase difference between two time series, over pairs of observations, which is not biased by the number of observations.
Here it is computed across a set of frequency bands and averaged with weights that follow the rhythms that the two time series share, so that no band is fixed in advance (denoted by `adaptive`).

Each time series is band-pass filtered in bands that run from half to one and a half times their centre frequency, with centres a factor of $$\sqrt{2}$$ apart from 0.005 cycles per sample (or four cycles per recording, if that is higher) to 0.4 cycles per sample, and its instantaneous phase is taken from the Hilbert transform (denoted by `hilbert`).
In each band, the phase difference between the two time series is cut into segments, and the consistency is computed over pairs of samples in segments that are neither the same nor adjacent, which leaves out the dependence between nearby samples of a filtered signal.
The weight of a band is the product of the power of the two time series in that band, each relative to the 1/_f_ trend of its own power spectrum.

The value lies in \[−1, 1], and is about zero for independent time series and 1 for a constant phase lag, whatever the lag.
It does not change with the sign or scale of either time series.

Coupling in a rhythm that stands little above the 1/_f_ trend of either time series gets little weight.
Rhythms slower than about 13 cycles per recording are not seen.
A phase difference that drifts by about a cycle over the recording gives a negative value.
A time series shorter than 46 samples is not appropriate and gives NaN.

<details>

<summary>Spectrally Weighted Phase Consistency Estimator</summary>

* `ppc_hilbert_adaptive`

</details>

***

> ## Wavelet Coherence
>
> [_<mark style="color:blue;">Keywords</mark>_](../glossary-of-terms.md#keywords)_<mark style="color:blue;">: undirected, linear, bivariate, frequency-dependent, strength.</mark>_
>
> _<mark style="color:purple;">Base Identifier:</mark>_ `wtc`
>
> _<mark style="color:red;">Key References:</mark>_ Torrence & Webster (1999), _J. Climate_ 12, 2679; Grinsted, Moore & Jevrejeva (2004), _Nonlinear Process. Geophys._ 11, 561; Torrence & Compo (1998), _Bull. Am. Meteorol. Soc._ 79, 61

Wavelet coherence is the squared coherence between two time series, estimated locally in time and frequency:

$$
R^2(f, t) = \frac{|S(W_x W_y^*)|^2}{S(|W_x|^2)\, S(|W_y|^2)},
$$

where $$W(f, t)$$ are the Morlet wavelet coefficients of each time series and $$S$$ smooths in time and across neighbouring frequencies.
The value is the average of $$R^2$$ over time and then over the frequencies of one of the three ranges, from a grid of 64 frequencies between zero and the Nyquist frequency.
Time points close to either end of the recording, where the wavelets run past the end, are left out, and so are frequencies for which that leaves less than half of the recording.

The value lies in \[0, 1], and is 1 for identical time series.
Because the coherence is estimated locally before it is averaged, it stays high when the coupling is transient, or when its sign or phase lag changes during the recording, where the coherence of the whole recording cancels.

Each local estimate pools few independent samples, so the value is biased upward: independent time series give values well above zero, by an amount set by the smoothing rather than by the length of the recording.
Compare values with each other or with surrogates, not with zero.
A time series too short for any of the wavelets is not appropriate and gives NaN.

<details>

<summary>Wavelet Coherence Estimators</summary>

* `wtc_wavelet_mean_fs-1_fmin-0_fmax-0-5`
* `wtc_wavelet_mean_fs-1_fmin-0_fmax-0-25`
* `wtc_wavelet_mean_fs-1_fmin-0-25_fmax-0-5`

</details>

***
