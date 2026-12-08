# BeyondRECIST — Revision Notebooks

This directory contains the Julia notebooks used to reproduce the computational analyses, figures, and supplementary analyses associated with the revised Beyond RECIST manuscript. The notebooks are numbered according to the analysis workflow, from exploratory data analysis and global sensitivity analysis to Bayesian inference, prior sensitivity analyses, decision tree classification, and virtual tumor simulations.

## 1. Julia environment and installation

The `beyondRECIST/` directory contains the `Project.toml` and `Manifest.toml` files specifying the Julia environment used for these analyses.

Install Julia and launch it from the `Revision_Notebooks/` directory. Run the following commands in the Julia REPL to activate the project and install its dependencies:

```julia
using Pkg
Pkg.activate("beyondRECIST")
Pkg.instantiate()
Pkg.precompile()
```

The `Manifest.toml` file records the resolved package versions. Use a Julia version compatible with the supplied manifest (the `julia_version` entry provides the original version).

The notebooks use a Julia Jupyter kernel. If one is not already installed, install and register IJulia:

```julia
using Pkg
Pkg.activate()  # Default Julia environment
Pkg.add("IJulia")
using IJulia
IJulia.installkernel("Julia BeyondRECIST", "--project=$(abspath("beyondRECIST"))")
```

## 2. Required files and directory structure

The following layout is expected for running the full workflow. The `data/` directory must be available alongside the notebooks, even if the data are distributed separately elsewhere in the repository.

```text
Revision_Notebooks/
├── README.md
├── beyondRECIST/
│   ├── Project.toml
│   └── Manifest.toml
├── data/
│   ├── data_all.csv
│   ├── data_location_general.csv
│   ├── data_response.csv
│   └── IMC.csv
├── 01_RECIST_Exploratory_Data_Analysis.ipynb
├── 02_Morris_Global_Sensitivity_Analysis_Simplified.ipynb
├── 03_01_MCMC.ipynb
├── 03_02_MCMC_Diagnostics.ipynb
├── 04_01_5D_predictive_comparison_plots.ipynb
├── 04_02_5D_mcmc_marginal_and_joint_posterior_corner_plots.ipynb
├── 04_03_3D_predictive_comparison_plots.ipynb
├── 04_04_3D_mcmc_marginal_and_joint_posterior_corner_plots.ipynb
├── 04_05_decision_tree_parameter_subset_analysis.ipynb
├── 05_virtual_tumor_simulations_and_validation.ipynb
├── chains_five_parameter/
└── chains_three_parameter/
```

### Input data

| File | Description |
| --- | --- |
| `data/data_all.csv` | Longitudinal tumor measurements, organized as alternating rows of measurement times and tumor sizes for each lesion. |
| `data/data_location_general.csv` | General metastatic site labels corresponding to the lesions in `data_all.csv`. |
| `data/data_response.csv` | Patient classification and lesion grouping information used in patient-level analyses. |
| `data/IMC.csv` | Imaging mass cytometry-derived information used for the α₆ boost analysis in Figure 5. |


### MCMC chains

The downstream analyses use posterior samples stored as JLD files. These can be generated using `03_01_MCMC.ipynb` or supplied as precomputed chains in the following directories:

```text
chains_five_parameter/
├── baseline/
├── minor_five_half_mean/
├── minor_five_double_mean/
├── minor_five_half_sd/
└── minor_five_double_sd/

chains_three_parameter/
├── chains_baseline/
├── chains_smaller_mean/
├── chains_larger_mean/
├── chains_narrow_sd/
├── chains_wider_sd/
├── chains_stress_beta3_low/
├── chains_stress_beta3_high/
├── chains_stress_beta4_low/
├── chains_stress_beta4_high/
├── chains_stress_alpha6_low/
└── chains_stress_alpha6_high/
```

Each prior specification contains 55 lesion-specific files, named `chain_array1.jld` through `chain_array55.jld`. The posterior sample matrix is stored under the JLD key `data`.

| Inference | Prior specifications | Matrix dimensions per lesion | Column order |
| --- | ---: | --- | --- |
| Five-parameter | 5 | 8,000 × 6 | β₁, β₂, β₃, β₄, α₆, σ |
| Three-parameter | 11 | 8,000 × 4 | β₃, β₄, α₆, σ |

Each matrix contains four chains of 2,000 draws, stacked consecutively by chain. The additional column σ is the observational noise parameter. The complete collection comprises 880 JLD files (275 five-parameter and 605 three-parameter files).

## 3. Notebook descriptions

### 01 — Exploratory data analysis

**`01_RECIST_Exploratory_Data_Analysis.ipynb`**

Explores longitudinal tumor measurements and response patterns, including RECIST-based response classification.

### 02 — Global sensitivity analysis

**`02_Morris_Global_Sensitivity_Analysis_Simplified.ipynb`**

Performs Morris global sensitivity analysis of the deterministic tumor–immune model, including comparisons of model parameterizations and sensitivity to initial conditions. These analyses inform the selection of parameters for Bayesian inference.

### 03 — Bayesian inference and MCMC diagnostics

**`03_01_MCMC.ipynb`**

Performs lesion-specific Bayesian inference using five-parameters (β₁, β₂, β₃, β₄, α₆) and three-parameters (β₃, β₄, α₆). Both include the observational noise parameter σ. The notebook implements the baseline and alternative prior specifications reported in the manuscript: half/double prior means and standard deviations for both frameworks, and individual low/high prior perturbations of β₃, β₄, and α₆ for three-parameter inference. Posterior samples are saved in the corresponding chain directories.

**`03_02_MCMC_Diagnostics.ipynb`**

Loads the saved posterior samples and calculates convergence diagnostics, including R̂ and bulk and tail effective sample sizes (ESS). Generates the summary tables reported in the supplementary material.

### 04 — Prior sensitivity and parameter subset analyses

**`04_01_5D_predictive_comparison_plots.ipynb`**

Compares prior predictive, lesion-specific posterior predictive, pooled site posterior predictive, and Gamma-fitted site predictive simulations under the baseline and four alternative five-parameter priors.

**`04_02_5D_mcmc_marginal_and_joint_posterior_corner_plots.ipynb`**

Generates marginal and pairwise joint posterior density plots for the five inferred model parameters, pooled by metastatic site, under the baseline and alternative priors.

**`04_03_3D_predictive_comparison_plots.ipynb`**

Compares prior predictive, lesion-specific posterior predictive, pooled site posterior predictive, and Gamma-fitted site predictive simulations under the baseline, four alternative five-parameter priors, and the six extreme prior perturbations. Generates site-level PR, SD, and PD response-proportion heatmaps and change-from-baseline heatmaps.

**`04_04_3D_mcmc_marginal_and_joint_posterior_corner_plots.ipynb`**

Generates marginal and pairwise joint posterior density plots for β₃, β₄, and α₆ across metastatic sites and three-parameter prior specifications.

**`04_05_decision_tree_parameter_subset_analysis.ipynb`**

Evaluates all 31 nonempty subsets of the five inferred model parameters using decision trees with maximum depths of one and two. Classification tasks include increasing versus decreasing tumor size, liver versus lung, and liver versus lymph node. The analysis uses lesion-grouped cross-validation and lesion-level majority voting across posterior draws. Exports classification accuracy, parameter subset comparisons, and feature selection summaries.

### 05 — Virtual tumor simulations and validation

**`05_virtual_tumor_simulations_and_validation.ipynb`**

Uses baseline three-parameter posterior samples to construct site-specific, patient-specific, and combined site–patient Gamma distributions for virtual tumor simulations. The notebook includes:

- Site-level, patient-level, and combined virtual tumor predictions and validation figure panels.
- Early tumor dynamics boxplots, including time to nadir, depth at nadir, and area under the curve over the first 25 days.
- Transient CTL stimulation analysis, with a twofold increase in α₆ during days 14–21, used for the supplementary intervention figure.
- IMC-informed α₆ boost simulations used to generate Figure 5.