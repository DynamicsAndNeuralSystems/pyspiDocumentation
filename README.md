---
cover: .gitbook/assets/pyspi_banner2 (1).png
coverY: 0
layout:
  width: default
  cover:
    visible: true
    size: hero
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

# Welcome to pyspi

{% hint style="warning" %}
**pyspi 3.0.0 is out, and these pages are being updated for it.**
Much of this documentation still describes pyspi 2.x, whose API, SPI names and installation differ from 3.0.
Until the update is complete, the [README](https://github.com/DynamicsAndNeuralSystems/pyspi#readme), the [CHANGELOG](https://github.com/DynamicsAndNeuralSystems/pyspi/blob/main/CHANGELOG.md) (with its [migration table](https://github.com/DynamicsAndNeuralSystems/pyspi/blob/main/CHANGELOG.md#migrating-from-2x)) and the [3.0.0 release notes](https://github.com/DynamicsAndNeuralSystems/pyspi/releases/tag/v3.0.0) are the current reference.
{% endhint %}


_pyspi (\`pie-spy\`)_ is a comprehensive python library for computing hundreds of statistics of pairwise interactions (SPIs) directly from multivariate time series (MTS) data.

_pyspi_ is described in O.M. Cliff, A.G. Bryant, J.T. Lizier, N. Tsuchiya, B.D. Fulcher, [Unifying pairwise interactions in complex dynamics](https://doi.org/10.1038/s43588-023-00519-x), _Nature Computational Science_ (2023).
A [free-to-read version](https://rdcu.be/dn3JB) and an [arXiv preprint](https://arxiv.org/abs/2201.11941) are also available.

## _pyspi_ features

* Easy access to **231 statistics** (in the default `full` set) for quantifying the relationship between a pair of time series.
* **Open source**, easy-to-use framework, written in pure Python with no Java or other external software to install.
* **Comprehensive** across statistics for pairwise interactions, including information theoretic, causal inference, distance similarity, and spectral measures.
* Compute **hundreds** of SPIs on your multivariate time-series data in just a few **lines of code**, or from the command line.
* **Bundled SPI sets** for every budget, from 4 SPIs for a quick check to cost-pruned sets for large batches.
* **Quality codes** for every value, saying whether a NaN means an error or a statistic that is not appropriate for the data.
* **Parallel computation and checkpoints**, so long runs use several cores and resume where they stopped.

## Getting Started

<table data-view="cards"><thead><tr><th align="center"></th><th align="center"></th><th data-hidden data-card-cover data-type="files"></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td align="center"><strong>Installation</strong></td><td align="center">Install <em>pyspi</em> on your system.</td><td><a href=".gitbook/assets/install_light.png">install_light.png</a></td><td><a href="installing-and-using-pyspi/installation/">installation</a></td></tr><tr><td align="center"><strong>Start Here</strong></td><td align="center">Get started using <em>pyspi</em> quickly.</td><td><a href=".gitbook/assets/getting_started_light.png">getting_started_light.png</a></td><td><a href="installing-and-using-pyspi/usage/walkthrough-tutorials/getting-started-a-simple-demonstration.md">getting-started-a-simple-demonstration.md</a></td></tr><tr><td align="center"><strong>Examples</strong></td><td align="center"><em>pyspi</em> usage examples and tutorials.</td><td><a href=".gitbook/assets/examples_light.png">examples_light.png</a></td><td><a href="installing-and-using-pyspi/usage/walkthrough-tutorials/">walkthrough-tutorials</a></td></tr></tbody></table>

## SPI Descriptions

Want to know what each SPI in _pyspi_ computes? Access a high level summary of SPIs with the summary table or delve into the specifics with detailed descriptions fo each.&#x20;

<table data-view="cards"><thead><tr><th align="center"></th><th align="center"></th><th data-hidden data-card-cover data-type="files"></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td align="center"><strong>Summary Table</strong></td><td align="center">A table of SPIs included in <em>pyspi</em>.</td><td><a href=".gitbook/assets/table_of_spis_light.png">table_of_spis_light.png</a></td><td><a href="information-about-pyspi/spis/table-of-spis.md">table-of-spis.md</a></td></tr><tr><td align="center"><strong>SPI Descriptions</strong></td><td align="center">Detailed descriptions of SPIs included in <em>pyspi</em>. </td><td><a href=".gitbook/assets/got_light (1).png">got_light (1).png</a></td><td><a href="information-about-pyspi/spis/spi-descriptions/">spi-descriptions</a></td></tr></tbody></table>

## Publications using _pyspi_

An ever-growing list of publications that use _pyspi._

<table data-view="cards"><thead><tr><th align="center"></th><th data-hidden data-card-cover data-type="files"></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td align="center"><strong>List of Publications</strong></td><td><a href=".gitbook/assets/spi_descriptions_light.png">spi_descriptions_light.png</a></td><td><a href="information-about-pyspi/publications-using-pyspi.md">publications-using-pyspi.md</a></td></tr></tbody></table>

***

## Additional Pages

<table data-view="cards"><thead><tr><th align="center"></th><th align="center"></th><th data-hidden data-card-cover data-type="files"></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td align="center"><strong>Advanced Usage</strong></td><td align="center">Advanced functionality in <em>pyspi.</em> </td><td><a href=".gitbook/assets/adv_usage_light.png">adv_usage_light.png</a></td><td><a href="installing-and-using-pyspi/usage/advanced-usage/">advanced-usage</a></td></tr><tr><td align="center"><strong>FAQ</strong></td><td align="center"><p>Frequently asked </p><p>questions.</p></td><td><a href=".gitbook/assets/FAQ_light.png">FAQ_light.png</a></td><td><a href="installing-and-using-pyspi/usage/faq.md">faq.md</a></td></tr><tr><td align="center"><strong>Development</strong></td><td align="center">Developers guide and contributions.</td><td><a href=".gitbook/assets/dev_light.png">dev_light.png</a></td><td><a href="development/development/">development</a></td></tr><tr><td align="center"><strong>API</strong></td><td align="center">A technical manual for <em>pyspi</em> functions and classes.</td><td><a href=".gitbook/assets/API_light.png">API_light.png</a></td><td><a href="information-about-pyspi/api-reference/">api-reference</a></td></tr><tr><td align="center"><strong>Troubleshooting</strong></td><td align="center">Troubleshooting guide for <em>pyspi</em> installation.</td><td><a href=".gitbook/assets/troubleshooting_vector_icon (1).png">troubleshooting_vector_icon (1).png</a></td><td><a href="installing-and-using-pyspi/installation/troubleshooting.md">troubleshooting.md</a></td></tr></tbody></table>

***
