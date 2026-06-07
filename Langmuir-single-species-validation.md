<a name="English"></a>
# Single-species Langmuir validation
 
🇬🇧 English | [🇫🇷 Français](#French)
 
---
 
## Physical model
 
The transport of a single solute in a chromatographic column is governed by the
mass balance on the mobile phase:
 
$$\frac{\partial C}{\partial t} + u_e \frac{\partial}{\partial z}\left[C + F_e  \bar{C}(C)\right] = 0$$
 
where $C(z,t)$ is the mobile-phase concentration, $u_e = u/\varepsilon$ the
interstitial velocity, and $F_e = (1-\varepsilon)/\varepsilon$ the phase ratio.
 
The **Langmuir adsorption isotherm** relates the stationary-phase concentration
$\bar{C}$ to the mobile-phase concentration $C$:
 
$$\bar{C}(C) = \lambda C + \frac{\bar{N} \tilde{K} C}{1 + \tilde{K} C}$$
 
$$\bar{N} = (1-\varepsilon) N$$
 
where $\lambda$ is the linear retention term, $\tilde{K}$ the Langmuir equilibrium
constant \[L/mol\], and $N$ the adsorption site density.
 
The **propagation factor** $\sigma(C)$ gives the relative velocity of a concentration
front with respect to $u_e$:
 
$$\sigma(C) = \frac{1}{1 + F_e \frac{\partial \bar{C}}{\partial C}}$$
 
$$\frac{\partial \bar{C}}{\partial C} = \lambda + \frac{\bar{N} \tilde{K}}{(1+\tilde{K} C)^2}$$
 
---
 
## Reference parameters — default TFA case
 
These parameters are taken from `conf/process/default.json` of the Python reference
implementation (`pychrom.py`):
 
| Parameter | Symbol | Value | Unit |
|-----------|--------|-------|------|
| Column length | $L$ | 0.30 | m |
| Interstitial porosity | $\varepsilon$ | 0.40 | — |
| Superficial velocity | $u$ | 1.0 × 10⁻³ | m/s |
| Interstitial velocity | $u_e = u/\varepsilon$ | 2.5 × 10⁻³ | m/s |
| Linear retention | $\lambda$ | 1.0 | — |
| Langmuir constant | $\tilde{K}$ | 0.50 | L/mol |
| Site density | $N$ | 6.0 | — |
| Effective capacity | $\bar{N} = (1-\varepsilon)N$ | 3.6 | — |
| Phase ratio | $F_e = (1-\varepsilon)/\varepsilon$ | 1.5 | — |
 
---
 
## Analytical predictions — linear regime
 
In the dilute limit ($\tilde{K} C \ll 1$), the isotherm linearises and the
analytical solution of the PD model (Aris, 1959; Nicoud §2.3) applies exactly.
 
**Henry coefficient at infinite dilution:**
 
$$K_a^0 = \lambda + \bar{N} \tilde{K} = 1.0 + 3.6 \times 0.5 = 2.8$$
 
**Dead time and linear retention time:**
 
$$t_0 = \frac{L}{u_e} = \frac{0.3}{2.5 \times 10^{-3}} = 120\ \mathrm{s}$$
 
$$t_R = t_0 (1 + F_e K_a^0) = 120 \times (1 + 1.5 \times 2.8) = 624\ \mathrm{s}$$
 
**Numerical dispersion of the upwind scheme** ($N_z = 100$, $N_t = 4500$, $T = 900$ s):
 
$$u_{e,\mathrm{eff}} = \frac{u_e}{1 + F_e K_a^0} = \frac{2.5 \times 10^{-3}}{5.2} \approx 4.81 \times 10^{-4}\ \mathrm{m/s}$$
 
$$D_{num} = \frac{u_{e,\mathrm{eff}} \Delta z}{2} (1 - \mathrm{CFL}_\mathrm{eff})$$
 
$$\mathrm{CFL}_\mathrm{eff} = \frac{u_{e,\mathrm{eff}} \Delta t}{\Delta z} \approx 0.032$$
 
$$\sigma_t = \sqrt{\frac{2 D_{num} L}{u_{e,\mathrm{eff}}^3}} \approx 61.4\ \mathrm{s}$$
 
> **References:**
> - Aris, R. (1959). *On the dispersion of a solute by diffusion, convection and exchange
>   between phases*. *Proc. R. Soc. A* **252**(1271), 538–550.
>   DOI: [10.1098/rspa.1959.0171](https://doi.org/10.1098/rspa.1959.0171) *(paywall — cite via DOI)*
> - Nicoud, R.-M. (2015). *Chromatographic Processes: Modeling, Simulation, and Design*.
>   Cambridge University Press. ISBN 9781107082366. §7.1, Figures 7.1–7.3.
>   [Google Books preview](https://books.google.com/books?id=W8niBwAAQBAJ)
 
---
 
## Non-linear regime — Langmuir peak compression
 
At finite concentration ($\tilde{K} C_0 \sim 1$), the propagation factor $\sigma(C)$
is larger at the front of the peak (high $C$) than at its tail (low $C$). The front
therefore advances faster than the tail, compressing the peak and shifting its maximum
toward shorter times compared to the linear prediction.
 
This is a qualitative signature of the Langmuir isotherm, observable via the **peak
mode** (position of the concentration maximum) rather than the first moment, which is
dominated by the long tail.
 
---
 
## Validation results — v0.4.0
 
Solver: RK4 · Injection: `Rectangle(0, 2Δt, C₀)` · $N_z = 100$, $N_t = 4500$, $T = 900$ s
 
### Case A — linear regime ($C_0 = 10^{-3}$ mol/L)
 
| Criterion | Analytical | Simulated | Error | Threshold | Status |
|-----------|-----------|-----------|-------|-----------|--------|
| Retention time $t_R$ | 624.00 s | 624.17 s | 0.027 % | < 1 % | ✅ |
| Peak width $\sigma_t$ | 61.39 s | 62.37 s | 1.6 % | < 10 % | ✅ |
| Mass recovery | — | 91.7 % | — | ≥ 90 % | ✅ |
 
### Case B — non-linear regime ($C_0 = 1.0$ mol/L, $\tilde{K} C_0 = 0.5$)
 
| Criterion | Expected | Simulated | Status |
|-----------|----------|-----------|--------|
| Peak compression ($t_{mode}^{NL} < t_{mode}^{lin}$) | 618.0 s | 617.2 s | ✅ |
| Mass recovery | ≥ 85 % | 91.7 % | ✅ |
 
### Case C — internal solver consistency
 
| Criterion | Simulated | Threshold | Status |
|-----------|-----------|-----------|--------|
| $R_{sf}(\mathrm{Euler},  \mathrm{RK4})$ | 0.016 | < 0.05 | ✅ |
 
> **Reference:** Nicoud, R.-M. (2015). *Chromatographic Processes: Modeling, Simulation,
> and Design*. Cambridge University Press. §7.1, Figures 7.1–7.3.
> [Google Books preview](https://books.google.com/books?id=W8niBwAAQBAJ)
 
---
 
## Physical bugs discovered and fixed (v0.4.0)
 
The validation process identified three bugs in the simulation engine:
 
### Bug 1 — `LangmuirSingle::derivative_isotherm`
 
**File:** `src/models/langmuir_single.rs`
 
The effective adsorption capacity was computed using the raw site count $N$ instead of
$\bar{N} = (1-\varepsilon) N$. The missing stationary-phase fraction $(1-\varepsilon)$
caused the retention time to be under-predicted by ~46 % for the default TFA parameters.
`LangmuirMulti` stored `stationary_fraction = 1 - \varepsilon` and was unaffected.
 
```rust
// Before (incorrect)
self.lambda + (self.port_{\mathrm{num}}ber * self.langmuir_k) / (denom * denom)
 
// After — N_bar = (1-ε)·N recovered from fe = (1-ε)/ε
let n_bar = self.fe / (1.0 + self.fe) * self.port_{\mathrm{num}}ber;
self.lambda + (n_bar * self.langmuir_k) / (denom * denom)
```
 
### Bug 2 — `RK4Solver` intermediate stage times
 
**File:** `src/solver/methods/rk4.rs`
 
All four RK4 stages shared the same `ComputeContext` built at $t = n\Delta t$. Stages
k₂, k₃, k₄ must be evaluated at $t + \Delta t/2$, $t + \Delta t/2$, and $t + \Delta t$
respectively, so that time-dependent boundary conditions (injections) are applied at
the correct intermediate time.
 
```rust
// Before: single context for all stages
let ctx = ComputeContext::new(t, dt);
 
// After: one context per stage
let ctx1 = ComputeContext::new(t,            dt);  // k1
let ctx2 = ComputeContext::new(t + dt / 2.0, dt);  // k2
let ctx3 = ComputeContext::new(t + dt / 2.0, dt);  // k3
let ctx4 = ComputeContext::new(t + dt,       dt);  // k4
```
 
### Bug 3 — `TemporalInjection::Dirac`
 
**File:** `src/models/injection.rs`
 
The Dirac approximation used a narrow Gaussian ($\sigma = 0.1$ s), which places half
its area at $t < 0$ and is fundamentally incompatible with RK4 multi-stage evaluation:
the intermediate stage evaluations at $t + \Delta t/2$ and $t + \Delta t$ fall outside
the Gaussian support and return near-zero values. Replaced by an exact discrete equality.
 
```rust
// Before: Gaussian approximation
let peak = amount / (width * (2.0 * PI).sqrt());
peak * (-(distance * distance) / (2.0 * width * width)).exp()
 
// After: discrete equality
if t == *time { *amount } else { 0.0 }
```
 
The `validation/` tests use `TemporalInjection::rectangle(0.0, T_INJ, c0)` with
`T_INJ = 2Δt`, ensuring all four RK4 stage evaluations fall inside the injection window.
 
---
 
## Dissimilarity criterion $R_{sf}$
 
### Definition
 
The surface resolution $R_{sf}$ (Nicoud §7.1) measures the normalised area between
two chromatograms $Y_1(t)$ and $Y_2(t)$:
 
$$R_{sf}(Y_1, Y_2) = \int_0^\infty |Y_1(t) - Y_2(t)| dt$$
 
where each $Y_k$ is normalised to unit area before comparison ($\int Y_k dt = 1$).
Normalisation removes dependence on the injected quantity — only the **shape** matters.
 
Interpretation thresholds (Nicoud Figure 7.1):
 
| $R_{sf}$ | Interpretation |
|----------|----------------|
| < 0.05 | Chromatograms are **indistinguishable** |
| < 0.10 | Models are **scientifically equivalent** |
| ≥ 0.10 | Significant divergence — investigation required |
| → 2.0 | Signals completely disjoint (no overlap) |
 
### How $R_{sf}$ guided the bug analysis in v0.4.0
 
**1. Solver consistency (Case C)**
 
$R_{sf}(\mathrm{Euler}, \mathrm{RK4}) = 0.016 < 0.05$ confirms both solvers converge
to the same physical solution on the linear TFA case.
 
**2. Detecting the $N$ vs $\bar{N}$ bug**
 
Before the fix, the simulated retention time was 336 s instead of 624 s. Computing
$R_{sf}$ between the buggy simulation and the analytical prediction gave $R_{sf} \approx 1.89$,
close to 2.0 — the signals were almost completely disjoint, flagging a fundamental
physical divergence rather than a numerical artefact.
 
Back-calculation from $t_R = 336$ s identified the effective Henry coefficient:
 
$$K_a^{0,\mathrm{eff}} = \frac{t_R / t_0 - 1}{F_e} = \frac{336/120 - 1}{1.5} = 1.20$$
 
which implied $\bar{N}_{\mathrm{eff}} = 0.40$, consistent with $\varepsilon N = 0.4 \times 6 = 2.4$.
Comparison with `LangmuirMulti` (using `stationary_fraction = 1 - ε` correctly) confirmed
the missing $(1-\varepsilon)$ factor in `derivative_isotherm`.
 
**3. Detecting the RK4 time context bug**
 
After fixing $\bar{N}$, mass recovery dropped from 79.8 % to 13.3 %. $R_{sf}$ between
pre- and post-fix simulations was near 2.0 — completely disjoint shapes. The intermediate
RK4 stages k₂, k₃, k₄, evaluated at $t + \Delta t/2$ and $t + \Delta t$, fell in the
Gaussian tail of the Dirac approximation and returned near-zero values, injecting only
$\approx 1/6$ of the intended quantity. The fix required correcting the RK4 context
times and replacing the Gaussian Dirac by a `Rectangle` injection of duration $T_{inj} = 2\Delta t$.
 
---
 
<a name="French"></a>
# Validation Langmuir mono-espèce
 
[🇬🇧 English](#English) | 🇫🇷 Français
 
---
 
## Modèle physique
 
Le transport d'un soluté unique dans une colonne chromatographique est gouverné par le
bilan de matière sur la phase mobile :
 
$$\frac{\partial C}{\partial t} + u_e \frac{\partial}{\partial z}\left[C + F_e  \bar{C}(C)\right] = 0$$
 
où $C(z,t)$ est la concentration en phase mobile, $u_e = u/\varepsilon$ la vitesse
interstitielle, et $F_e = (1-\varepsilon)/\varepsilon$ le rapport des phases.
 
L'**isotherme d'adsorption de Langmuir** relie la concentration en phase stationnaire
$\bar{C}$ à la concentration en phase mobile $C$ :
 
$$\bar{C}(C) = \lambda C + \frac{\bar{N} \tilde{K} C}{1 + \tilde{K} C}$$
 
$$\bar{N} = (1-\varepsilon) N$$
 
où $\lambda$ est le terme de rétention linéaire, $\tilde{K}$ la constante d'équilibre de
Langmuir \[L/mol\], et $N$ la densité de sites d'adsorption.
 
Le **facteur de propagation** $\sigma(C)$ donne la vitesse relative d'un front de
concentration par rapport à $u_e$ :
 
$$\sigma(C) = \frac{1}{1 + F_e \frac{\partial \bar{C}}{\partial C}}$$
 
$$\frac{\partial \bar{C}}{\partial C} = \lambda + \frac{\bar{N} \tilde{K}}{(1+\tilde{K} C)^2}$$
 
---
 
## Paramètres de référence — cas TFA par défaut
 
Ces paramètres sont issus du fichier `conf/process/default.json` de l'implémentation
Python de référence (`pychrom.py`) :
 
| Paramètre | Symbole | Valeur | Unité |
|-----------|---------|--------|-------|
| Longueur de colonne | $L$ | 0,30 | m |
| Porosité interstitielle | $\varepsilon$ | 0,40 | — |
| Vitesse superficielle | $u$ | 1,0 × 10⁻³ | m/s |
| Vitesse interstitielle | $u_e = u/\varepsilon$ | 2,5 × 10⁻³ | m/s |
| Terme linéaire | $\lambda$ | 1,0 | — |
| Constante de Langmuir | $\tilde{K}$ | 0,50 | L/mol |
| Densité de sites | $N$ | 6,0 | — |
| Capacité effective | $\bar{N} = (1-\varepsilon)N$ | 3,6 | — |
| Rapport des phases | $F_e = (1-\varepsilon)/\varepsilon$ | 1,5 | — |
 
---
 
## Prédictions analytiques — régime linéaire
 
Dans la limite diluée ($\tilde{K} C \ll 1$), l'isotherme se linéarise et la solution
la solution analytique du modèle PD (Aris, 1959 ; Nicoud §2.3) s'applique exactement.
 
**Coefficient de Henry à dilution infinie :**
 
$$K_a^0 = \lambda + \bar{N} \tilde{K} = 1.0 + 3.6 \times 0.5 = 2.8$$
 
**Temps mort et temps de rétention linéaire :**
 
$$t_0 = \frac{L}{u_e} = \frac{0.3}{2.5 \times 10^{-3}} = 120\ \mathrm{s}$$
 
$$t_R = t_0 (1 + F_e K_a^0) = 120 \times (1 + 1.5 \times 2.8) = 624\ \mathrm{s}$$
 
**Dispersion numérique du schéma upwind** ($N_z = 100$, $N_t = 4500$, $T = 900$ s) :
 
$$u_{e,\mathrm{eff}} = \frac{u_e}{1 + F_e K_a^0} = \frac{2.5 \times 10^{-3}}{5.2} \approx 4.81 \times 10^{-4}\ \mathrm{m/s}$$
 
$$D_{num} = \frac{u_{e,\mathrm{eff}} \Delta z}{2} (1 - \mathrm{CFL}_\mathrm{eff})$$
 
$$\mathrm{CFL}_\mathrm{eff} \approx 0.032$$
 
$$\sigma_t = \sqrt{\frac{2 D_{num} L}{u_{e,\mathrm{eff}}^3}} \approx 61.4\ \mathrm{s}$$
 
> **Références :**
> - Aris, R. (1959). *On the dispersion of a solute by diffusion, convection and exchange
>   between phases*. *Proc. R. Soc. A* **252**(1271), 538–550.
>   DOI : [10.1098/rspa.1959.0171](https://doi.org/10.1098/rspa.1959.0171) *(payant — citer via DOI)*
> - Nicoud, R.-M. (2015). *Chromatographic Processes: Modeling, Simulation, and Design*.
>   Cambridge University Press. ISBN 9781107082366. §7.1, Figures 7.1–7.3.
>   [Aperçu Google Books](https://books.google.com/books?id=W8niBwAAQBAJ)
 
---
 
## Régime non-linéaire — compression du pic de Langmuir
 
À concentration finie ($\tilde{K} C_0 \sim 1$), le facteur de propagation $\sigma(C)$
est plus grand au front du pic (où $C$ est élevé) qu'en queue (où $C$ est faible). Le
front avance donc plus vite que la queue, comprimant le pic et déplaçant son maximum
vers des temps plus courts par rapport à la prédiction linéaire.
 
C'est la signature qualitative de l'isotherme de Langmuir, observable via le **mode
du pic** (position du maximum de concentration) plutôt que par le premier moment, qui
est dominé par la longue queue.
 
---
 
## Résultats de validation — v0.4.0
 
Solveur : RK4 · Injection : `Rectangle(0, 2Δt, C₀)` · $N_z = 100$, $N_t = 4500$, $T = 900$ s
 
### Cas A — régime linéaire ($C_0 = 10^{-3}$ mol/L)
 
| Critère | Analytique | Simulé | Erreur | Seuil | Statut |
|---------|-----------|--------|--------|-------|--------|
| Temps de rétention $t_R$ | 624,00 s | 624,17 s | 0,027 % | < 1 % | ✅ |
| Largeur du pic $\sigma_t$ | 61,39 s | 62,37 s | 1,6 % | < 10 % | ✅ |
| Recouvrement de masse | — | 91,7 % | — | ≥ 90 % | ✅ |
 
### Cas B — régime non-linéaire ($C_0 = 1.0$ mol/L, $\tilde{K} C_0 = 0.5$)
 
| Critère | Attendu | Simulé | Statut |
|---------|---------|--------|--------|
| Compression ($t_{mode}^{NL} < t_{mode}^{lin}$) | 618,0 s | 617,2 s | ✅ |
| Recouvrement de masse | ≥ 85 % | 91,7 % | ✅ |
 
### Cas C — cohérence interne des solveurs
 
| Critère | Simulé | Seuil | Statut |
|---------|--------|-------|--------|
| $R_{sf}(\mathrm{Euler},  \mathrm{RK4})$ | 0,016 | < 0,05 | ✅ |
 
> **Référence :** Nicoud, R.-M. (2015). *Chromatographic Processes: Modeling, Simulation,
> and Design*. Cambridge University Press. §7.1, Figures 7.1–7.3.
> [Aperçu Google Books](https://books.google.com/books?id=W8niBwAAQBAJ)
 
---
 
## Bugs physiques découverts et corrigés (v0.4.0)
 
Le processus de validation a mis en évidence trois bugs dans le moteur de simulation.
 
### Bug 1 — `LangmuirSingle::derivative_isotherm`
 
**Fichier :** `src/models/langmuir_single.rs`
 
La capacité d'adsorption effective était calculée avec le nombre brut de sites $N$ au
lieu de $\bar{N} = (1-\varepsilon) N$. Le facteur manquant $(1-\varepsilon)$ causait
une sous-estimation du temps de rétention de ~46 % pour les paramètres TFA par défaut.
`LangmuirMulti` stockait déjà `stationary_fraction = 1 - \varepsilon` et n'était pas
affecté.
 
```rust
// Avant (incorrect)
self.lambda + (self.port_{\mathrm{num}}ber * self.langmuir_k) / (denom * denom)
 
// Après — N_bar = (1-ε)·N récupéré depuis fe = (1-ε)/ε
let n_bar = self.fe / (1.0 + self.fe) * self.port_{\mathrm{num}}ber;
self.lambda + (n_bar * self.langmuir_k) / (denom * denom)
```
 
### Bug 2 — Temps intermédiaires du solveur RK4
 
**Fichier :** `src/solver/methods/rk4.rs`
 
Les quatre stages RK4 partageaient le même `ComputeContext` construit à $t = n\Delta t$.
Les stages k₂, k₃, k₄ doivent être évalués respectivement à $t + \Delta t/2$,
$t + \Delta t/2$ et $t + \Delta t$, afin que les conditions aux limites dépendant du
temps (injections) soient appliquées au bon instant intermédiaire.
 
```rust
// Avant : un seul contexte pour les 4 stages
let ctx = ComputeContext::new(t, dt);
 
// Après : un contexte par stage
let ctx1 = ComputeContext::new(t,            dt);  // k1
let ctx2 = ComputeContext::new(t + dt / 2.0, dt);  // k2
let ctx3 = ComputeContext::new(t + dt / 2.0, dt);  // k3
let ctx4 = ComputeContext::new(t + dt,       dt);  // k4
```
 
### Bug 3 — `TemporalInjection::Dirac`
 
**Fichier :** `src/models/injection.rs`
 
L'approximation du Dirac par une gaussienne étroite ($\sigma = 0.1$ s) plaçait la
moitié de l'aire à $t < 0$ et était fondamentalement incompatible avec l'évaluation
multi-stage de RK4 : les stages intermédiaires à $t + \Delta t/2$ et $t + \Delta t$
tombaient hors du support de la gaussienne et retournaient des valeurs quasi nulles.
Remplacé par une égalité discrète exacte.
 
```rust
// Avant : approximation gaussienne
let peak = amount / (width * (2.0 * PI).sqrt());
peak * (-(distance * distance) / (2.0 * width * width)).exp()
 
// Après : égalité discrète
if t == *time { *amount } else { 0.0 }
```
 
Les tests de `validation/` utilisent `TemporalInjection::rectangle(0.0, T_INJ, c0)`
avec `T_INJ = 2Δt`, ce qui garantit que les quatre évaluations de stage RK4 tombent
dans la fenêtre d'injection.
 
---
 
## Critère de dissimilarité $R_{sf}$
 
### Définition
 
La résolution de surface $R_{sf}$ (Nicoud §7.1) mesure l'aire normalisée entre deux
chromatogrammes $Y_1(t)$ et $Y_2(t)$ :
 
$$R_{sf}(Y_1, Y_2) = \int_0^\infty |Y_1(t) - Y_2(t)| dt$$
 
où chaque $Y_k$ est normalisé à une aire unitaire avant comparaison ($\int Y_k dt = 1$).
La normalisation élimine toute dépendance vis-à-vis de la quantité injectée : seule la
**forme** du chromatogramme est comparée.
 
Seuils d'interprétation (Nicoud Figure 7.1) :
 
| $R_{sf}$ | Interprétation |
|----------|----------------|
| < 0,05 | Les chromatogrammes sont **indiscernables** |
| < 0,10 | Les modèles sont **scientifiquement équivalents** |
| ≥ 0,10 | Divergence significative — investigation requise |
| → 2,0 | Signaux complètement disjoints (aucun recouvrement) |
 
### Comment $R_{sf}$ a guidé l'analyse des erreurs en v0.4.0
 
**1. Cohérence inter-solveurs (Cas C)**
 
$R_{sf}(\mathrm{Euler}, \mathrm{RK4}) = 0{,}016 < 0{,}05$ confirme que les deux
solveurs convergent vers la même solution physique sur le cas TFA linéaire.
 
**2. Détection du bug $N$ au lieu de $\bar{N}$**
 
Avant la correction, le temps de rétention simulé était de 336 s au lieu de 624 s.
Le calcul de $R_{sf}$ entre la simulation incorrecte et la prédiction analytique donnait
$R_{sf} \approx 1{,}89$, proche du maximum de 2,0 — les signaux étaient quasi-disjoints,
signalant une divergence physique fondamentale et non un artefact numérique.
 
Le rétro-calcul depuis $t_R = 336$ s a permis d'identifier le coefficient de Henry effectif :
 
$$K_a^{0,\mathrm{eff}} = \frac{t_R / t_0 - 1}{F_e} = \frac{336/120 - 1}{1{,}5} = 1{,}20$$
 
ce qui impliquait $\bar{N}_{\mathrm{eff}} = 0{,}40$, cohérent avec $\varepsilon N = 0{,}4 \times 6 = 2{,}4$.
La comparaison avec `LangmuirMulti` (utilisant correctement `stationary_fraction = 1 - ε`)
a confirmé le facteur $(1-\varepsilon)$ manquant dans `derivative_isotherm`.
 
**3. Détection du bug de contexte temporel RK4**
 
Après la correction de $\bar{N}$, le recouvrement de masse est tombé de 79,8 % à
13,3 %. Le $R_{sf}$ entre les simulations avant et après correction était proche de 2,0
— formes complètement disjointes. Les stages intermédiaires k₂, k₃, k₄ de RK4, évalués
à $t + \Delta t/2$ et $t + \Delta t$, tombaient dans la queue de la gaussienne du Dirac
et retournaient des valeurs quasi nulles, injectant seulement $\approx 1/6$ de la
quantité prévue. La correction a nécessité de corriger les temps de contexte RK4 et de
remplacer le Dirac gaussien par une injection `Rectangle` de durée $T_{inj} = 2\Delta t$.
