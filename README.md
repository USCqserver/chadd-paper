[![PRX Quantum](https://img.shields.io/badge/PRX_Quantum-6%2C_020354_(2025)-blue.svg)](https://doi.org/10.1103/1d4l-73x6)
[![arXiv](https://img.shields.io/badge/arXiv-2406.13901-b31b1b.svg)](https://arxiv.org/abs/2406.13901)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.15572005.svg)](https://doi.org/10.5281/zenodo.15572005)
[![GitHub release](https://img.shields.io/github/v/release/USCqserver/chadd-paper?include_prereleases&label=pre-release&logo=github)](https://github.com/USCqserver/chadd-paper/releases)

# Data Repository for "Efficient Chromatic-Number-Based Multi-Qubit Decoherence and Crosstalk Suppression"

Amy F. Brown and Daniel A. Lidar

## Description
This repository contains the aggregate data and notebooks to recreate the plots contained in the Chromatic-Hadamard Dynamical Decoupling (CHaDD) paper published in _PRX Quantum_:

**"Efficient Chromatic-Number-Based Multiqubit Decoherence and Crosstalk Suppression"**  

Amy F. Brown and Daniel A. Lidar, _PRX Quantum_ **6**, 020354 (2025)

[Published article](https://doi.org/10.1103/1d4l-73x6) · [arXiv preprint](https://arxiv.org/abs/2406.13901)

This repository is archived on Zenodo at the following DOI: [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.15572005.svg)](https://doi.org/10.5281/zenodo.15572005).

The latest release and the history of releases can be found in the GitHub release archive: [![GitHub release](https://img.shields.io/github/v/release/USCqserver/chadd-paper?include_prereleases&label=pre-release&logo=github)](https://github.com/USCqserver/chadd-paper/releases).

## Installation
First, verify that you have Poetry installed and available in your `$PATH`.
Poetry can be installed from the command line by running
```shell
curl -sSL https://install.python-poetry.org | python3 -
```
On MacOS, the `poetry` command can be added to your `$PATH` as follows:
```shell
export PATH="/Users/YOUR-USERNAME/.local/bin:$PATH"
```
To install `chadd-paper`, simply run the following command in the root repository directory:
```shell
poetry install
```
To install a Jupyter kernel for `chadd-paper`, run
```shell
poetry run python -m ipykernel install --user --name=chadd-paper
```

## Contents
```
github.com/USCqserver/chadd-paper
├── README.md
├── notebooks/
│   └── plot_chadd_experiments.ipynb  # recreate plots in the CHaDD paper
├── chadd/
│   └── __init__.py  # utilities relating to CHaDD
├── data/
│   └── aggregate/
│       └── ibm_brisbane/
│           ├── experiment_samples.pickle
│           └── params.yaml
├── pyproject.toml  # dependencies
└── poetry.lock
```

## Usage
To reproduce the plots contained in the CHaDD paper, run
```bash
jupyter notebook notebooks/plot_chadd_experiments.ipynb
```

## Funding Acknowledgement
This material is based upon work supported by, or in part by, the U.S. Army Research Laboratory and the U.S. Army Research Office under contract/grant number W911NF2310255.
This research was supported by the Office of the Director of National Intelligence (ODNI), Intelligence Advanced Research Projects Activity (IARPA) and the Army Research Office, under the Entangled Logical Qubits program through Cooperative Agreement Number W911NF-23-2-0216.

## Citation

Please cite the published CHaDD paper and data repository as follows:

> **Efficient Chromatic-Number-Based Multiqubit Decoherence and Crosstalk Suppression**  
> Amy F. Brown, Daniel A. Lidar  
> _PRX Quantum_ **6**, 020354 (2025)  
> DOI: [10.1103/1d4l-73x6](https://doi.org/10.1103/1d4l-73x6)

> **Data Repository for "Efficient Chromatic-Number-Based Multi-Qubit Decoherence and Crosstalk Suppression"**  
> Amy F. Brown, Daniel A. Lidar  
> DOI: [10.5281/zenodo.15572005](https://doi.org/10.5281/zenodo.15572005)

BibTeX:
```bibtex
@article{brown2025efficientchromaticnumberbasedmultiqubitdecoherence,
    title={Efficient Chromatic-Number-Based Multiqubit Decoherence and Crosstalk Suppression},
    author={Amy F. Brown and Daniel A. Lidar},
    journal={PRX Quantum},
    volume={6},
    number={2},
    pages={020354},
    month=jun,
    year={2025},
    publisher={American Physical Society},
    eprint={2406.13901},
    archivePrefix={arXiv},
    primaryClass={quant-ph},
    doi={10.1103/1d4l-73x6},
    url={https://doi.org/10.1103/1d4l-73x6},
}
@software{amy_f_brown_2025_15572005,
    title={Data Repository for "Efficient Chromatic-Number-Based Multi-Qubit Decoherence and Crosstalk Suppression"},
    author={Amy F. Brown and Daniel A. Lidar},
    month=jun,
    year=2025,
    publisher={Zenodo},
    doi={10.5281/zenodo.15572005},
    url={https://doi.org/10.5281/zenodo.15572005},
}
```
