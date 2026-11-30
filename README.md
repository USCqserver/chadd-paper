[![PRX Quantum](https://img.shields.io/badge/PRX_Quantum-6%2C_020354_(2025)-blue.svg)](https://doi.org/10.1103/1d4l-73x6)
[![CHaDD arXiv](https://img.shields.io/badge/CHaDD_arXiv-2406.13901-b31b1b.svg)](https://arxiv.org/abs/2406.13901)
[![CGDD arXiv](https://img.shields.io/badge/CGDD_arXiv-2609.30175-b31b1b.svg)](https://arxiv.org/abs/2609.30175)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.15572005.svg)](https://doi.org/10.5281/zenodo.15572005)
[![GitHub release](https://img.shields.io/github/v/release/USCqserver/chadd-paper?include_prereleases&label=pre-release&logo=github)](https://github.com/USCqserver/chadd-paper/releases)

# Data Repository for "Efficient Chromatic-Number-Based Multi-Qubit Decoherence and Crosstalk Suppression"
and its successor, "Trading Circuit Depth for Pulse Sparsity in Chromatic Dynamical Decoupling"

Amy F. Brown and Daniel A. Lidar

## Description
This repository contains aggregate data and notebooks to reproduce the experimental plots in two related papers on chromatic dynamical decoupling: the published Chromatic-Hadamard Dynamical Decoupling (CHaDD) paper and the follow-up preprint introducing Chromatic-Gray Dynamical Decoupling (CGDD).

### CHaDD

**"Efficient Chromatic-Number-Based Multiqubit Decoherence and Crosstalk Suppression"**  

Amy F. Brown and Daniel A. Lidar, _PRX Quantum_ **6**, 020354 (2025)

[Published article](https://doi.org/10.1103/1d4l-73x6) · [arXiv preprint](https://arxiv.org/abs/2406.13901)

### CGDD

**"Trading Circuit Depth for Pulse Sparsity in Chromatic Dynamical Decoupling"**

Amy F. Brown and Daniel A. Lidar, arXiv:2609.30175 (2026)

[arXiv preprint](https://arxiv.org/abs/2609.30175) · [Preprint DOI](https://doi.org/10.48550/arXiv.2609.30175)

This follow-up studies the tradeoff between circuit depth and pulse sparsity, introducing Chromatic-Binary Dynamical Decoupling (CBDD) and CGDD. The CGDD notebook and associated data are included here alongside the CHaDD experiments.

### Archived release

The CHaDD release is archived on Zenodo at the following DOI: [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.15572005.svg)](https://doi.org/10.5281/zenodo.15572005).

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
```text
chadd-paper/
├── README.md
├── LICENSE                                                   # USC-RLv4.0
├── chadd/
│   └── __init__.py                                           # utilities relating to CHaDD
├── data/
│   └── aggregate/
│       ├── cgdd_sequence_prrs.pkl                            # table of PRRs for the CGDD notebook
│       ├── ibm_brisbane/
│       │   ├── experiment_samples.pickle                     # CHaDD data
│       │   └── params.yaml
│       ├── ibm_kyiv/
│       │   ├── experiment_samples.pickle                     # CHaDD data
│       │   └── params.yaml
│       ├── ibm_sherbrooke/
│       │   ├── experiment_samples.pickle                     # CHaDD data
│       │   └── params.yaml
│       └── ibm_strasbourg/
│           ├── cgdd_experiment_samples_color_subsets.pickle  # CGDD data
│           ├── experiment_samples.pickle                     # CHaDD data
│           └── params.yaml
├── notebooks/
│   ├── plot_chadd_experiments.ipynb                          # recreate plots in the CHaDD paper
│   └── plot_cgdd_experiments.ipynb                           # recreate plots in the CGDD paper
├── pyproject.toml                                            # dependencies
└── poetry.lock
```

## Usage
To reproduce the experimental plots in the CHaDD paper, run
```bash
poetry run jupyter notebook notebooks/plot_chadd_experiments.ipynb
```

To reproduce the experimental plots in the CGDD preprint, run
```bash
poetry run jupyter notebook notebooks/plot_cgdd_experiments.ipynb
```

## Funding Acknowledgement
This material is based upon work supported by, or in part by, the U.S. Army Research Laboratory and the U.S. Army Research Office under contract/grant number W911NF2310255.
This research was supported by the Office of the Director of National Intelligence (ODNI), Intelligence Advanced Research Projects Activity (IARPA) and the Army Research Office, under the Entangled Logical Qubits program through Cooperative Agreement Number W911NF-23-2-0216.

## Citation

Please cite the paper corresponding to the experiments you use (CHaDD, CGDD, or both), along with the data repository.

> **Efficient Chromatic-Number-Based Multiqubit Decoherence and Crosstalk Suppression**  
> Amy F. Brown, Daniel A. Lidar  
> _PRX Quantum_ **6**, 020354 (2025)  
> DOI: [10.1103/1d4l-73x6](https://doi.org/10.1103/1d4l-73x6)

> **Trading Circuit Depth for Pulse Sparsity in Chromatic Dynamical Decoupling**  
> Amy F. Brown, Daniel A. Lidar  
> arXiv:2609.30175 (2026)  
> DOI: [10.48550/arXiv.2609.30175](https://doi.org/10.48550/arXiv.2609.30175)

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
@misc{brown2026tradingcircuitdepth,
    title={Trading Circuit Depth for Pulse Sparsity in Chromatic Dynamical Decoupling},
    author={Amy F. Brown and Daniel A. Lidar},
    year={2026},
    eprint={2609.30175},
    archivePrefix={arXiv},
    primaryClass={quant-ph},
    doi={10.48550/arXiv.2609.30175},
    url={https://arxiv.org/abs/2609.30175},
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
