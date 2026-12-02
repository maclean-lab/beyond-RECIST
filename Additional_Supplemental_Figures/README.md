# Additional Supplemental Figures

This directory contains additional supplemental figures accompanying the manuscript. These figures include marginal and joint posterior distributions, comparisons of predicted tumor trajectories across alternative prior specifications, individual tumor fits to the mathematical model, and patient-specific longitudinal tumor measurements. Representative examples of the prior perturbation analyses are provided in the Manuscript's Supplementary Material.

## Prior specifications

The prior specifications used in the Bayesian parameter inference analyses are described in the Methods and the corresponding prior distribution table in the manuscript.

- Baseline: Baseline prior distributions.
- Perturbations: Half mean, Double mean, Half SD, and Double SD prior specifications, applied simultaneously to all inferred model parameters.
- Extreme perturbations: Six prior specifications favoring smaller or larger values of one of $\beta_3$, $\beta_4$, or $\alpha_6$, while the remaining prior distributions are held at their baseline specifications.

## Directory contents

### 5D_mcmc_marginal_and_joint_posterior_plots

Corner plots showing the marginal and joint posterior distributions of $\beta_1$, $\beta_2$, $\beta_3$, $\beta_4$, and $\alpha_6$ pooled across tumors by metastatic site under alternative prior specifications.

Diagonal panels show the marginal prior distributions (dashed black lines) and posterior distributions (solid orange lines), while lower-triangular panels show the pairwise joint posterior distributions as density contours.

### 3D_mcmc_marginal_and_joint_posteriors_plots

Corner plots showing the marginal and joint posterior distributions of $\beta_3$, $\beta_4$, and $\alpha_6$ pooled across tumors by metastatic site under both alternative and extreme prior specifications.

Diagonal panels show the marginal prior distributions (dashed black lines) and posterior distributions (solid orange lines), while lower-triangular panels show the pairwise joint posterior distributions as density contours.

### 3D_predictive_comparison_plots

Predicted tumor trajectories across alternative prior specifications using three-parameter Bayesian inference, with 500 simulations per panel. This directory contains two subdirectories:

- perturbation: Comparisons across the baseline prior specification and four prior perturbations.
- extreme_perturbation: Comparisons across the baseline prior specification and six extreme prior perturbations.

Columns represent prior specifications, while rows represent predictions generated from:

1. Prior distributions.
2. Tumor-specific posterior distributions.
3. Pooled site-specific posterior distributions.
4. Gamma distributions fitted to pooled site-specific posterior samples.

Solid colored lines represent median predicted tumor trajectories, with shaded regions indicating the 5th–95th percentile predictive intervals. Black points and connecting lines represent observed longitudinal tumor measurements.

### tumor_data_fits_to_math_model

Individual tumor fits to the mathematical model for all 55 tumors analyzed in this study. Model parameters for the displayed fitted trajectories are set to the medians of their respective posterior distributions.

- Left panel: Black points represent observed tumor measurements. Red, yellow, green, and blue lines represent tumor cells, myeloid-derived suppressor cells (MDSCs), natural killer (NK) cells, and cytotoxic T lymphocytes (CTLs), respectively. Gray lines represent individual tumor cell population trajectories generated from MCMC posterior samples.
- Right panel: Black points represent observed tumor measurements, the purple line represents the predicted tumor cell population, and the shaded region indicates the 90% credible interval for posterior tumor trajectories.

### tumor_data_patient_plots

Patient-specific plots of observed longitudinal tumor measurements for all 20 patients analyzed in this study, grouped by patient to visualize the trajectories of individual tumors followed over time.

See Table 1 in the main text for the corresponding patient IDs, breast cancer subtypes, clinical response classifications, overall survival, imaging mass cytometry availability, number of tumors followed, and fraction of tumors that responded.
