<a name="English"></a>
# Multi-species Langmuir validation
 
🇬🇧 English | [🇫🇷 Français](#French)
 
> **Status:** validated in v0.4.1 — see [Validation results](#validation-results--v041) below.
> This page documents the physical model, reference parameters, and analytical
> predictions, followed by the simulated results from issue [#43](https://github.com/biface/chromatography/issues/43).
 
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
independently, and the single-species analytical solution (Aris, 1959; Nicoud §7.1)
applies per species.
 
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
 
The chromatographic resolution $R_s$ (half-peak-width definition) was not computed for
this case — validation was scoped to retention times and the $R_{sf}$ dissimilarity
criterion (see [Validation results](#validation-results--v041) below); a $\Delta t_R$
check serves as a simpler proxy for separation quality.
 
---
 
## Validation results — v0.4.1

Solver: RK4 · Injection: `Rectangle(0, 2Δt, C₀)`, shared across species · $N_z = 100$

### Ascorbic / Erythorbic — competitive Langmuir

$C_0 = 10^{-3}$ mol/L (dilute limit — competitive terms negligible, see analytical
predictions above) · $N_t = 4000$, $T = 800$ s

| Criterion | Analytical | Simulated | Error | Threshold | Status |
|-----------|-----------|-----------|-------|-----------|--------|
| $t_{R,A}$ (Ascorbic) | 448.0 s | 448.18 s | 0.040 % | < 1 % | ✅ |
| $t_{R,B}$ (Erythorbic) | 556.0 s | 556.17 s | 0.030 % | < 1 % | ✅ |
| $\Delta t_R$ (separation) | 108.0 s | 107.99 s | 0.006 % | < 1 % | ✅ |
| $R_{sf}(\mathrm{Euler}, \mathrm{RK4})$ | — | 0.0221 | — | < 0.05 | ✅ |

The stricter $\Delta t_R$ check (rather than per-species $t_R$ alone) guards against
errors that would partially cancel across species — Simulated Moving Bed (SMB) design
depends on the
*separation*, not the absolute retention times.

### Glucose / Fructose — linear regime only

Only the Henry (dilute-limit) coefficients $K_{gl} = 0.27$ and $K_{fr} = 0.46$ are
reported in the literature (Nicoud §10.1.2, Eq. (10.1), linear terms; concentrations in
g/L, SMB design context, see above) — no standalone pulse-injection case with an absolute column
geometry or retention time in seconds is given. The quadratic/synergistic terms of Eq.
(10.1) are out of scope here (tracked for a post-v0.4.1 milestone).

**Parameter mapping.** Column geometry is reused from the TFA reference case for
consistency within `validation/`: $L = 0.3$ m, $\varepsilon = 0.4$, $u = 10^{-3}$ m/s
(same $t_0 = 120$ s, $F_e = 1.5$ as the single-species TFA case). The Langmuir
parameters are chosen as $\lambda = 0$, $N = 1$, $\tilde{K} = K_H / (1-\varepsilon)$ so
that $K_a^0 = \bar{N}\tilde{K}$ reproduces the literature Henry constant $K_H$ exactly.
This decomposition does not affect the predicted retention time: in the linear regime
$t_R$ depends only on the product $\bar{N}\tilde{K}$, not on how it is split between $N$
and $\tilde{K}$, nor on the concentration unit (g/L vs mol/L), since $K_a^0$ is a pure
dilute-limit ratio.

| Species | $K_H$ | $\lambda$ | $\tilde{K}$ | $N$ | $K_a^0 = \bar{N}\tilde{K}$ | $t_R = t_0(1+F_e K_a^0)$ |
|---------|-------|-----------|-------------|-----|------------------------------|----------------------------|
| Glucose | 0.27 | 0.0 | 0.4500 | 1 | 0.27 | $120(1+1.5\times0.27)=168.6$ s |
| Fructose | 0.46 | 0.0 | 0.7667 | 1 | 0.46 | $120(1+1.5\times0.46)=202.8$ s |

**Results** ($C_0 = 10^{-3}$ mol/L, $N_t = 2000$, $T = 400$ s):

| Criterion | Analytical | Simulated | Error | Threshold | Status |
|-----------|-----------|-----------|-------|-----------|--------|
| $t_R$ (Glucose) | 168.6 s | 168.78 s | 0.107 % | < 1 % | ✅ |
| $t_R$ (Fructose) | 202.8 s | 202.98 s | 0.089 % | < 1 % | ✅ |
| $R_{sf}(\mathrm{Euler}, \mathrm{RK4})$ | — | 0.0611 | — | < 0.05 (informational) | ⚠️ |

$R_{sf} = 0.0611$ sits above the "indistinguishable" threshold (0.05) but below the
"scientifically equivalent" one (0.10, Nicoud §7.1) — not a failure (no test asserts
against it), but worth noting: this case has a ~3–4× shorter retention window than the
TFA/acids cases at the same $\Delta t = 0.2$ s, so the same time step carries
proportionally more weight in numerical dispersion. No action taken; flagged for
awareness if this case is extended later.

All values reproducible via `cargo run --example validation_report`.
 
---
 
<a name="French"></a>
# Validation Langmuir multi-espèces
 
[🇬🇧 English](#English) | 🇫🇷 Français
 
> **Statut :** validé en v0.4.1 — voir [Résultats de validation](#résultats-de-validation--v041) ci-dessous.
> Cette page documente le modèle physique, les paramètres de référence et les
> prédictions analytiques, suivis des résultats simulés de l'issue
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
indépendamment et la solution analytique mono-espèce (Aris, 1959 ; Nicoud §7.1)
s'applique par espèce.
 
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
 
La résolution chromatographique $R_s$ (au sens de la demi-largeur à mi-hauteur) n'a pas
été calculée pour ce cas — la validation s'est limitée aux temps de rétention et au
critère de dissimilarité $R_{sf}$ (voir [Résultats de validation](#résultats-de-validation--v041)
ci-dessous) ; un contrôle sur $\Delta t_R$ sert de proxy plus simple pour la qualité de
séparation.
 
---
 
## Résultats de validation — v0.4.1

Solveur : RK4 · Injection : `Rectangle(0, 2Δt, C₀)`, partagée entre espèces · $N_z = 100$

### Acide ascorbique / Acide érythorbique — Langmuir compétitif

$C_0 = 10^{-3}$ mol/L (limite diluée — termes compétitifs négligeables, voir
prédictions analytiques ci-dessus) · $N_t = 4000$, $T = 800$ s

| Critère | Analytique | Simulé | Erreur | Seuil | Statut |
|---------|-----------|--------|--------|-------|--------|
| $t_{R,A}$ (Ascorbique) | 448,0 s | 448,18 s | 0,040 % | < 1 % | ✅ |
| $t_{R,B}$ (Érythorbique) | 556,0 s | 556,17 s | 0,030 % | < 1 % | ✅ |
| $\Delta t_R$ (séparation) | 108,0 s | 107,99 s | 0,006 % | < 1 % | ✅ |
| $R_{sf}(\mathrm{Euler}, \mathrm{RK4})$ | — | 0,0221 | — | < 0,05 | ✅ |

Le contrôle plus strict sur $\Delta t_R$ (plutôt que $t_R$ par espèce seul) protège
contre des erreurs qui s'annuleraient partiellement entre espèces — le dimensionnement
en lit mobile simulé (« Simulated Moving Bed », SMB) dépend de la
*séparation*, pas des temps de rétention absolus.

### Glucose / Fructose — régime linéaire uniquement

Seuls les coefficients de Henry (limite diluée) $K_{gl} = 0.27$ et $K_{fr} = 0.46$ sont
rapportés dans la littérature (Nicoud §10.1.2, Eq. (10.1), termes linéaires ;
concentrations en g/L, contexte de dimensionnement SMB, voir ci-dessus) — aucun cas d'injection pulsée
autonome avec géométrie de colonne absolue ou temps de rétention en secondes n'est
donné. Les termes quadratiques/synergiques de l'Eq. (10.1) sont hors périmètre ici
(prévus pour un jalon post-v0.4.1).

**Correspondance des paramètres.** La géométrie de colonne est reprise du cas de
référence TFA pour rester cohérent au sein de `validation/` : $L = 0.3$ m,
$\varepsilon = 0.4$, $u = 10^{-3}$ m/s (mêmes $t_0 = 120$ s, $F_e = 1.5$ que le cas TFA
mono-espèce). Les paramètres de Langmuir sont choisis comme $\lambda = 0$, $N = 1$,
$\tilde{K} = K_H / (1-\varepsilon)$ de sorte que $K_a^0 = \bar{N}\tilde{K}$ reproduise
exactement la constante de Henry $K_H$ de la littérature. Cette décomposition n'affecte
pas le temps de rétention prédit : en régime linéaire, $t_R$ ne dépend que du produit
$\bar{N}\tilde{K}$, pas de sa répartition entre $N$ et $\tilde{K}$, ni de l'unité de
concentration (g/L vs mol/L), puisque $K_a^0$ est un rapport pur en limite diluée.

| Espèce | $K_H$ | $\lambda$ | $\tilde{K}$ | $N$ | $K_a^0 = \bar{N}\tilde{K}$ | $t_R = t_0(1+F_e K_a^0)$ |
|--------|-------|-----------|-------------|-----|------------------------------|----------------------------|
| Glucose | 0,27 | 0,0 | 0,4500 | 1 | 0,27 | $120(1+1,5\times0,27)=168,6$ s |
| Fructose | 0,46 | 0,0 | 0,7667 | 1 | 0,46 | $120(1+1,5\times0,46)=202,8$ s |

**Résultats** ($C_0 = 10^{-3}$ mol/L, $N_t = 2000$, $T = 400$ s) :

| Critère | Analytique | Simulé | Erreur | Seuil | Statut |
|---------|-----------|--------|--------|-------|--------|
| $t_R$ (Glucose) | 168,6 s | 168,78 s | 0,107 % | < 1 % | ✅ |
| $t_R$ (Fructose) | 202,8 s | 202,98 s | 0,089 % | < 1 % | ✅ |
| $R_{sf}(\mathrm{Euler}, \mathrm{RK4})$ | — | 0,0611 | — | < 0,05 (informatif) | ⚠️ |

$R_{sf} = 0,0611$ se situe au-dessus du seuil « indiscernable » (0,05) mais en dessous
du seuil « scientifiquement équivalent » (0,10, Nicoud §7.1) — pas un échec (aucun test
n'en dépend), mais à noter : ce cas a une fenêtre de rétention 3 à 4× plus courte que
les cas TFA/acides pour le même $\Delta t = 0,2$ s, donc le même pas de temps pèse
proportionnellement plus sur la dispersion numérique. Aucune action requise ; signalé
pour information si ce cas est étendu plus tard.

Toutes les valeurs sont reproductibles via `cargo run --example validation_report`.
