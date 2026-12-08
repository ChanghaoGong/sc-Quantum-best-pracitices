# QBMVAE Single-Cell Best Practices

An executable, notebook-style tutorial for QBMVAE and scVI analysis of public single-cell bone-marrow data.

## Tutorial

The [GitHub Pages site](https://changhaogong.github.io/sc-Quantum-best-pracitices/) contains six rendered chapters with code and saved outputs, plus a full-workflow notebook preview. The [tutorial kit](downloads/QBMVAE_Colab_BestPractice_kit.zip) includes the runnable notebooks, Python 3.10 environment requirements, and QBMVAE runtime code.

The site uses the public NeurIPS 2021 bone-marrow benchmark examples. Input HDF5 matrices are not included. See the tutorial kit README for data sources and setup instructions.

## Deploy

GitHub Actions publishes the static site from the repository root on pushes to `main`. In repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions** if Pages is not enabled yet.
