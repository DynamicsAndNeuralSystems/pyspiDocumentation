---
description: How the spectral SPIs define frequency bands, and how to set bands in Hz.
coverY: 0
---

# Frequency bands

_pyspi_ is sampling-rate agnostic: a dataset carries no sampling rate.
The bundled spectral SPIs use normalised frequency, in cycles per sample, so a band `[0, 0.25]` covers 0 to `fs / 4` whatever the true sampling rate `fs`, and a frequency in Hz is the normalised one times `fs`.

## Bands in Hz

To define bands in Hz, set `fs`, `fmin` and `fmax` on the multitaper and wavelet entries of a [custom config](creating-a-reduced-spi-set.md).
For example, coherence over 8–12 Hz at 250 Hz, with the identifier `cohmag_multitaper_mean_fs-250_fmin-8_fmax-12`:

```yaml
.statistics.spectral:
  CoherenceMagnitude:
    configs:
      - {fs: 250, fmin: 8, fmax: 12}
```

The conditional VAR (`cpdc`, `cgpdc`, `cddtf`, `pcohmag`) and phase-amplitude coupling (`pac`) entries take cycles per sample only, so divide their band edges by `fs`.

## Bands that cannot be used

A band outside `[0, fs / 2]` is refused when the config is loaded.
A band that holds no frequency of the series' frequency grid, which depends on its length, gives NaN labelled not appropriate, with its reason in `calc.not_appropriate`.
