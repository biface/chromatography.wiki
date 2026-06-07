<a name="English"></a>
# Multi-species Langmuir validation
 
🇬🇧 English | [🇫🇷 Français](#French)
 
> **Status:** planned for v0.4.x — validation tests not yet implemented.
> This page documents the physical model, reference parameters, and analytical
> predictions. Results will be added when issue [#43](https://github.com/biface/chromatography/issues/43) is closed.
 
---
 
## Physical model — competitive Langmuir isotherm
 
For $n$ species competing for the same adsorption sites, the mobile-phase mass balance
for species $i$ is:
 
$$\frac{\partial C_i}{\partial t} + u_e \frac{\partial}{\partial z}\left[C_i + F_e  \bar{C}_i(\mathbf{C})\right] = 0$$
 
The **competitive Langmuir isotherm** couples all species through a shared denominator:
 
$$\bar{C}_i(\mathbf{C}) = \lambda_i C_i + \frac{\bar{N}_i \tilde{K}_i C_i}{1 + \displaystyle\sum_{j=1}^{n} \tilde{K}_j C_j}$$
 
$$\bar{N}_i = (1-\varepsilon) N_i$$
 
The Jacobian of the stationary-phase concentration vector with respect to the
mobile-phase vector is:
 
$$\mathbf{M}_{ij} = \frac{\partial \bar{C}_i}{\partial C_j}$$
 
For the diagonal terms:
 
$$M_{ii} = \lambda_i + \frac{\bar{N}_i \tilde{K}_i (1 + \sum_{j \neq i}\tilde{K}_j C_j)}{\left(1 + \sum_j \tilde{K}_j C_j\right)^2}$$
 
For the off-diagonal terms ($i \neq j$):
 
$$M_{ij} = -\frac{\bar{N}_i \tilde{K}_i \tilde{K}_j C_i}{\left(1 + \sum_k \tilde{K}_k C_k\right)^2}$$
 
The numerical propagation at each time step involves inverting the matrix
$(\mathbf{I} + F_e \mathbf{M})$, which is implemented in `LangmuirMulti::compute_physics`.
 
---
 
## Reference parameters — Ascorbic / Erythorbic case
 
These parameters are used in the `acids_multi` example (`examples/acids_multi.rs`):
 
| Parameter | Symbol | Ascorbic (A) | Erythorbic (B) | Unit |
|-----------|--------|-------------|----------------|------|
| Column length | $L$ | 0.25 | 0.25 | m |
| Porosity | $\varepsilon$ | 0.40 | 0.40 | — |
| Superficial velocity | $u$ | 1.0 × 10⁻³ | 1.0 × 10⁻³ | m/s |
| Linear retention | $\lambda_i$ | 1.0 | 1.0 | — |
| Langmuir constant | $\tilde{K}_i$ | 1.1 | 1.7 | L/mol |
| Site density | $N_i$ | 2.0 | 2.0 | — |
| Effective capacity | $\bar{N}_i$ | 1.2 | 1.2 | — |
 
Species A (Ascorbic, lower $\tilde{K}$) elutes first; species B (Erythorbic, higher
$\tilde{K}$) elutes later.
 
---
 
## Analytical predictions — linear regime ($C_0 \to 0$)
 
In the dilute limit, the competitive isotherm decouples: each species behaves
independently, and the single-species Lapidus-Amundson solution applies per species.
 
**Common parameters:**
 
$$u_e = \frac{u}{\varepsilon} = \frac{10^{-3}}{0.4} = 2.5 \times 10^{-3}\ \mathrm{m/s}$$
 
$$t_0 = \frac{L}{u_e} = \frac{0.25}{2.5 \times 10^{-3}} = 100\ \mathrm{s}$$
 
$$F_e = \frac{1-\varepsilon}{\varepsilon} = 1.5$$
 
**Henry coefficients and retention times:**
 
| Species | $K_a^0 = \lambda + \bar{N}\tilde{K}$ | $t_R = t_0(1 + F_e K_a^0)$ |
|---------|--------------------------------------|------------------------------|
| A (Ascorbic) | $1.0 + 1.2 \times 1.1 = 2.32$ | $100 \times (1 + 1.5 \times 2.32) = 448\ \mathrm{s}$ |
| B (Erythorbic) | $1.0 + 1.2 \times 1.7 = 3.04$ | $100 \times (1 + 1.5 \times 3.04) = 556\ \mathrm{s}$ |
 
**Peak separation and resolution:**
 
$$\Delta t_R = t_{R,B} - t_{R,A} = 108\ \mathrm{s}$$
 
The chromatographic resolution $R_s$ (half-peak-width definition) will be computed
from the simulated peak widths once the validation tests are implemented.
 
---
 
## Planned validation tests (issue #43)
 
The following tests will be added to `validation/main.rs`:
 
| Test | Criterion |
|------|-----------|
| `acids_tfa_retention_time_A` | $\|t_{R,A}^{sim} - 448\| / 448 < 2\%$ |
| `acids_tfa_retention_time_B` | $\|t_{R,B}^{sim} - 556\| / 556 < 2\%$ |
| `acids_tfa_mass_conservation` | recovery ≥ 85 % per species |
| `acids_tfa_elution_order` | $t_{R,A}^{sim} < t_{R,B}^{sim}$ |
| `acids_euler_vs_rk4_rsf` | $R_{sf}(\mathrm{Euler}, \mathrm{RK4}) < 0.05$ per species |
 
---
 
<a name="French"></a>
# Validation Langmuir multi-espèces
 
[🇬🇧 English](#English) | 🇫🇷 Français
 
> **Statut :** prévu pour la v0.4.x — tests de validation non encore implémentés.
> Cette page documente le modèle physique, les paramètres de référence et les
> prédictions analytiques. Les résultats seront ajoutés à la clôture de l'issue
> [#43](https://github.com/biface/chromatography/issues/43).
 
---
 
## Modèle physique — isotherme de Langmuir compétitif
 
Pour $n$ espèces en compétition pour les mêmes sites d'adsorption, le bilan de matière
en phase mobile pour l'espèce $i$ est :
 
$$\frac{\partial C_i}{\partial t} + u_e \frac{\partial}{\partial z}\left[C_i + F_e  \bar{C}_i(\mathbf{C})\right] = 0$$
 
L'**isotherme de Langmuir compétitif** couple toutes les espèces via un dénominateur
commun :
 
$$\bar{C}_i(\mathbf{C}) = \lambda_i C_i + \frac{\bar{N}_i \tilde{K}_i C_i}{1 + \displaystyle\sum_{j=1}^{n} \tilde{K}_j C_j}$$
 
$$\bar{N}_i = (1-\varepsilon) N_i$$
 
La matrice jacobienne de la concentration en phase stationnaire par rapport à la
concentration en phase mobile est :
 
$$\mathbf{M}_{ij} = \frac{\partial \bar{C}_i}{\partial C_j}$$
 
Termes diagonaux :
 
$$M_{ii} = \lambda_i + \frac{\bar{N}_i \tilde{K}_i (1 + \sum_{j \neq i}\tilde{K}_j C_j)}{\left(1 + \sum_j \tilde{K}_j C_j\right)^2}$$
 
Termes hors-diagonale ($i \neq j$) :
 
$$M_{ij} = -\frac{\bar{N}_i \tilde{K}_i \tilde{K}_j C_i}{\left(1 + \sum_k \tilde{K}_k C_k\right)^2}$$
 
La propagation numérique à chaque pas de temps nécessite l'inversion de la matrice
$(\mathbf{I} + F_e \mathbf{M})$, implémentée dans `LangmuirMulti::compute_physics`.
 
---
 
## Paramètres de référence — cas Acide ascorbique / Acide érythorbique
 
Ces paramètres sont utilisés dans l'exemple `acids_multi` (`examples/acids_multi.rs`) :
 
| Paramètre | Symbole | Ascorbique (A) | Érythorbique (B) | Unité |
|-----------|---------|---------------|------------------|-------|
| Longueur de colonne | $L$ | 0,25 | 0,25 | m |
| Porosité | $\varepsilon$ | 0,40 | 0,40 | — |
| Vitesse superficielle | $u$ | 1,0 × 10⁻³ | 1,0 × 10⁻³ | m/s |
| Terme linéaire | $\lambda_i$ | 1,0 | 1,0 | — |
| Constante de Langmuir | $\tilde{K}_i$ | 1,1 | 1,7 | L/mol |
| Densité de sites | $N_i$ | 2,0 | 2,0 | — |
| Capacité effective | $\bar{N}_i$ | 1,2 | 1,2 | — |
 
L'espèce A (ascorbique, $\tilde{K}$ plus faible) élue en premier ; l'espèce B
(érythorbique, $\tilde{K}$ plus élevé) élue en second.
 
---
 
## Prédictions analytiques — régime linéaire ($C_0 \to 0$)
 
Dans la limite diluée, l'isotherme compétitif se découple : chaque espèce se comporte
indépendamment et la solution de Lapidus-Amundson mono-espèce s'applique par espèce.
 
**Paramètres communs :**
 
$$u_e = \frac{u}{\varepsilon} = 2.5 \times 10^{-3}\ \mathrm{m/s}$$
 
$$t_0 = \frac{L}{u_e} = 100\ \mathrm{s}$$
 
$$F_e = 1.5$$
 
**Coefficients de Henry et temps de rétention :**
 
| Espèce | $K_a^0 = \lambda + \bar{N}\tilde{K}$ | $t_R = t_0(1 + F_e K_a^0)$ |
|--------|--------------------------------------|------------------------------|
| A (Ascorbique) | $1.0 + 1.2 \times 1.1 = 2.32$ | $100 \times (1 + 1.5 \times 2.32) = 448\ \mathrm{s}$ |
| B (Érythorbique) | $1.0 + 1.2 \times 1.7 = 3.04$ | $100 \times (1 + 1.5 \times 3.04) = 556\ \mathrm{s}$ |
 
**Séparation et résolution des pics :**
 
$$\Delta t_R = t_{R,B} - t_{R,A} = 108\ \mathrm{s}$$
 
La résolution chromatographique $R_s$ (au sens de la demi-largeur à mi-hauteur) sera
calculée à partir des largeurs de pic simulées lors de l'implémentation des tests.
 
---
 
## Tests de validation prévus (issue #43)
 
Les tests suivants seront ajoutés à `validation/main.rs` :
 
| Test | Critère |
|------|---------|
| `acids_tfa_retention_time_A` | $\|t_{R,A}^{sim} - 448\| / 448 < 2\%$ |
| `acids_tfa_retention_time_B` | $\|t_{R,B}^{sim} - 556\| / 556 < 2\%$ |
| `acids_tfa_mass_conservation` | recouvrement ≥ 85 % par espèce |
| `acids_tfa_elution_order` | $t_{R,A}^{sim} < t_{R,B}^{sim}$ |
| `acids_euler_vs_rk4_rsf` | $R_{sf}(\mathrm{Euler}, \mathrm{RK4}) < 0.05$ par espèce |
