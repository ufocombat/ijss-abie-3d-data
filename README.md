# Numerical data for the orthotropic prism experiments

[Download the complete dataset](./ijss-abie-3d-data.zip). The paths below are relative to the extracted `Research_Data` directory.

[Browse the figures as SVG images](./figures_svg/).

Alexander O. Vatulyan and Viacheslav M. Shamshin

Associated manuscript — *Analysis of direct and inverse problems in time-harmonic anisotropic elasticity using alternative boundary integral equations of the first kind*.

These data accompany Figures 1–8 and the numerical comparison tables. Figure and table numbers in the filenames follow the submission PDF. Tables 3, 5 and 6 in that PDF correspond to Tables 2, 4 and 5 in the Markdown manuscript. The CSV files use UTF-8, a comma as the field separator, and a decimal point. Numerical values are stored at the precision of the calculations. The manuscript rounds them for presentation.

## Problem setup

Both examples use the same square prism with width and height $a=H=0.1$ m. The material is homogeneous and orthotropic, with no transverse isotropy. The prism undergoes time-harmonic vibrations. Its lower and upper bases are $\Gamma_1$ and $\Gamma_2$, respectively. The displacement vector is $\mathbf{u}$, and $\mathbf{t}$ is the traction vector defined using the outward normal.

### Direct problem

The lower base $\Gamma_1$ is clamped, and all four lateral faces $\Gamma_3$–$\Gamma_6$ are traction-free. A prescribed normal pressure acts on the upper base $\Gamma_2$. Its amplitude is $p=p_0[1-2(y_1^2+y_2^2)]$, where $p_0=32.6\,\mathrm{kPa}$. It is largest at the center and vanishes at the corners. The unknown boundary fields are the reaction traction on the lower base and the displacement on the upper base and lateral faces.

![Direct problem schematic showing the prescribed downward pressure, traction-free lateral faces, and clamped lower base](images/direct_problem.svg)

### Inverse problem

The upper base $\Gamma_2$ is inaccessible. The inputs are the observed displacement on each lateral face, the known zero lateral traction, and the clamp condition on $\Gamma_1$. The unknowns are displacement and traction on the upper base and the reaction traction on the lower base.

![Inverse problem schematic showing the inaccessible upper base, observation faces, and clamped lower base](images/inverse_problem.svg)

## Model and units

`model_parameters.json` gives the prism dimensions, stiffness matrix in the article coordinate system, pressure, nondimensional frequency, and reference meshes. The prism has width and height $a=0.1$ m. Its normalized coordinates are $y_1=x_1/a$, $y_2=x_2/a$, and $y_3=x_3/a-1/2$. The six faces are numbered as in the manuscript. Face 1 is clamped, face 2 carries the normal pressure, faces 3 and 4 are at $x_1=-a/2$ and $x_1=a/2$, and faces 5 and 6 are at $x_2=-a/2$ and $x_2=a/2$.

Displacement columns use nanometres (`nm`) or micrometres (`um`). Traction columns use Pa, kPa or MPa, as given in the headers or the RMS unit column. The simulations use $\widehat{\omega}=2$ with $C_*=3.26$ GPa, $u_*=1$ µm and $t_*=0.0326$ MPa.

## Figure data

| File in `figures/` | Contents | Figure |
|---|---|---|
| `figure_01_characteristic_sheets.csv` and `figure_01_characteristic_sheets.npz` | The same three real characteristic sheets, ordered from outer to inner. The CSV gives the direction angles in radians, Cartesian coordinates $\boldsymbol{\kappa}=a\boldsymbol{\alpha}$, and the Christoffel eigenvalue divided by $C_*$. The NPZ preserves the angular grids and arrays used for plotting. | [Figure 1 (SVG)](figures_svg/figure_01_characteristic_sheets.svg) |
| `figure_02_profiles.csv` | The three traction components on the central line of the clamped base ($x_2=a/4$, $x_3=0$, and $\lvert x_1\rvert\leq 0.45a$). The reference is the graded $28^3$ Q2 finite element result. | [Figure 2 (SVG)](figures_svg/figure_02_clamped_base_tractions.svg) |
| `figure_03_profiles.csv` | The three displacement components along $x_2=a/4$ on the upper base. The reference is the graded $28^3$ Q2 finite element result. | [Figure 3 (SVG)](figures_svg/figure_03_upper_base_displacements.svg) |
| `figure_04_profiles.csv` | Displacement profiles on faces 3 and 4 at $x_2=a/4$, indexed by $y_3$. The reference is the graded $28^3$ Q2 finite element result. | [Figure 4 (SVG)](figures_svg/figure_04_displacements_x1_faces.svg) |
| `figure_05_profiles.csv` | Displacement profiles on faces 5 and 6 at $x_1=a/4$, indexed by $y_3$. The reference is the graded $28^3$ Q2 finite element result. | [Figure 5 (SVG)](figures_svg/figure_05_displacements_x2_faces.svg) |
| `figure_06_singular_values.csv` | The 542 direct and 75 inverse singular values in descending order. Each series is divided by its own $s_1$ for the figure. The `last_retained` flag marks the final direction retained in each panel. | [Figure 6 (SVG)](figures_svg/figure_06_singular_values.svg) |
| `figure_07_profiles.csv` | Reconstructed and reference displacements on the upper base along $x_2=a/4$, without added noise and with $N_p=4$. The reference is the uniform $16^3$ Q2 finite element result. | [Figure 7 (SVG)](figures_svg/figure_07_reconstructed_displacements.svg) |
| `figure_08_profiles.csv` | Reconstructed tractions and the prescribed reference load on the same line as Figure 7, in MPa. | [Figure 8 (SVG)](figures_svg/figure_08_reconstructed_tractions.svg) |

In the profile files, `reference_*` defines the solid lines and `abie_*` gives the alternative boundary integral equation solution on the same coordinates. Plot circles at rows with `abie_marker=1`.

The NPZ keys for Figure 1 are `polar` (121 polar angles), `azimuth` (241 azimuth angles), `directions` (unit vectors indexed by the two angles), `eigenvalues` (three ascending eigenvalues per direction), and `kappa` (the Cartesian points indexed by polar angle, azimuth, sheet and coordinate). Angles are measured from the positive third axis and from the positive first axis towards the positive second axis, respectively.

## Error tables and observation data

| File | Contents |
|---|---|
| `tables/table_03_direct_component_errors.csv` | Componentwise relative $L^2$ discrepancies and RMS differences against the graded $28^3$ reference. Reaction tractions use the central square $\lvert x_1\rvert,\lvert x_2\rvert\leq0.45a$ of face 1. Displacements use each entire face from 2 to 6. The rows list the unknown components compared in the manuscript. |
| `tables/table_05_inverse_load_degree_errors.csv` | Numbers of coefficients, retained ranks, observation residuals and full upper-face vector errors for $N_p=2,3,4,5$, without added noise. |
| `tables/table_06_inverse_noise_summary.csv` | The mean upper-face errors and rank ranges for each of the five noise levels. Each level uses 20 realizations. |
| `tables/table_06_inverse_noise_realizations.csv` | Individual ranks and errors for all 100 runs used in the noise summary. Each realization index and random seed is shared across the five levels. |
| `supporting/reference_comparison_summary.csv` | The principal vector discrepancies, the graded mesh refinement comparison, and two diagnostics for the inverse observation data. |
| `supporting/inverse_lateral_observations.csv` | The paired displacement vectors from the uniform $16^3$ and $12^3$ FEM meshes, evaluated at the same 14,400 lateral quadrature points. Face coordinates and weights are dimensionless. The weights sum to one on each face. The known traction there is zero. |

The relative error in percent is $100\lVert \psi^{\mathrm{num}}-\psi^{\mathrm{ref}}\rVert_{L^2}/\lVert\psi^{\mathrm{ref}}\rVert_{L^2}$. The RMS difference divides the $L^2$ discrepancy by the square root of the face area. The error tables use surface quadrature on the stated regions. The profile files give the plotted sections. For Table 6, the reference values of $t_1$ and $t_2$ vanish, so the files report their RMS differences in kPa. The remaining error columns in that table are relative percentages.
