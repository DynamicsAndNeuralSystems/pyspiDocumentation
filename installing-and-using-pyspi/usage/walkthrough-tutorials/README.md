---
cover: >-
  https://images.unsplash.com/photo-1705579608433-25fba5aa1fdf?crop=entropy&cs=srgb&fm=jpg&ixid=M3wxOTcwMjR8MHwxfHJhbmRvbXx8fHx8fHx8fDE3MDgzODAyNjd8&ixlib=rb-4.0.3&q=85
coverY: 0
---

# Walkthrough Tutorials

Welcome to the hub of _pyspi_ applications, where you'll find a collection of practical examples showcasing the diverse capabilities of _pyspi_.

Each example includes a detailed step-by-step guide with real-world data, as well as best practices to help you get the most out of _pyspi_. Select an example below to begin exploring the versatility of _pyspi:_

## Tutorial notebooks

The [`tutorials` folder](https://github.com/DynamicsAndNeuralSystems/pyspi/tree/main/tutorials) of the _pyspi_ repository holds Jupyter notebooks that run with the current version of _pyspi_ and are committed with their outputs, so they can be read on GitHub without running them:

* [`pyspi_tutorial.ipynb`](https://github.com/DynamicsAndNeuralSystems/pyspi/blob/main/tutorials/pyspi_tutorial.ipynb) walks through the API: load data, run a `Calculator`, read the results and their quality codes, and budget the cost.
* [`case_study_basicmotions.ipynb`](https://github.com/DynamicsAndNeuralSystems/pyspi/blob/main/tutorials/case_study_basicmotions.ipynb) asks which SPIs tell smartwatch activities apart.
* [`case_study_fmri_rest_film.ipynb`](https://github.com/DynamicsAndNeuralSystems/pyspi/blob/main/tutorials/case_study_fmri_rest_film.ipynb) asks which SPIs tell watching a film from resting, in fMRI.

The two case studies show how to choose SPIs for a classification problem: compute a broad set of SPIs, score each one by cross-validated accuracy against a label-shuffled null, then interpret the winners.
Each downloads its public data, runs on a laptop in minutes, and is written to be copied as a template for your own data.

## Walkthroughs

<table data-view="cards"><thead><tr><th align="center"></th><th align="center"></th><th align="center"></th><th></th><th data-hidden data-card-cover data-type="image">Cover image</th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td align="center"></td><td align="center"><strong>Simple Demonstration</strong></td><td align="center">Get started with a simple demonstration</td><td></td><td><a href="../../../.gitbook/assets/fahrul-razi-BR6lrzCPYPk-unsplash.jpg">fahrul-razi-BR6lrzCPYPk-unsplash.jpg</a></td><td><a href="getting-started-a-simple-demonstration.md">getting-started-a-simple-demonstration.md</a></td></tr><tr><td align="center"></td><td align="center"><strong>Neuroimaging</strong></td><td align="center">fMRI time series</td><td></td><td><a href="../../../.gitbook/assets/google-deepmind-9Y4ronQmPjk-unsplash.jpg">google-deepmind-9Y4ronQmPjk-unsplash.jpg</a></td><td><a href="neuroimaging-fmri-time-series.md">neuroimaging-fmri-time-series.md</a></td></tr><tr><td align="center"></td><td align="center"><strong>Finance</strong></td><td align="center">Stock price time series</td><td></td><td><a href="../../../.gitbook/assets/m-ZzOa5G8hSPI-unsplash.jpg">m-ZzOa5G8hSPI-unsplash.jpg</a></td><td><a href="finance-stock-price-time-series.md">finance-stock-price-time-series.md</a></td></tr><tr><td align="center"></td><td align="center"><strong>Motion tracking</strong></td><td align="center">Motion-tracking data from a from a dyadic interaction task</td><td></td><td><a href="https://images.unsplash.com/photo-1543164904-8ff92670a192?crop=entropy&#x26;cs=srgb&#x26;fm=jpg&#x26;ixid=M3wxOTcwMjR8MHwxfHNlYXJjaHw1fHx0cmFja2luZ3xlbnwwfHx8fDE3ODQxNjc2ODd8MA&#x26;ixlib=rb-4.1.0&#x26;q=85">https://images.unsplash.com/photo-1543164904-8ff92670a192?crop=entropy&#x26;cs=srgb&#x26;fm=jpg&#x26;ixid=M3wxOTcwMjR8MHwxfHNlYXJjaHw1fHx0cmFja2luZ3xlbnwwfHx8fDE3ODQxNjc2ODd8MA&#x26;ixlib=rb-4.1.0&#x26;q=85</a></td><td><a href="motion-tracking.md">motion-tracking.md</a></td></tr><tr><td align="center"></td><td align="center"><strong>Distributed Calculations</strong></td><td align="center">Distribute your calculations on a PBS cluster</td><td></td><td><a href="../../../.gitbook/assets/distributed_small (1).png">distributed_small (1).png</a></td><td><a href="distributing-calculations.md">distributing-calculations.md</a></td></tr></tbody></table>
