<a name="English"></a>
# chrom-rs (English version)
 
🇬🇧 English | [🇫🇷 Français](#French)
 
---
 
chrom-rs is a Rust crate for simulating liquid chromatography processes based on the Langmuir adsorption isotherm. It provides numerical solvers (Forward Euler and RK4), a CLI, JSON/YAML configuration, and a scientific validation framework.
 
$$\frac{\partial C}{\partial t} + \sigma(C)\, u_e \frac{\partial C}{\partial z} = 0$$
 
$$\sigma(C) = \frac{1}{1 + F_e \frac{\partial \bar{C}}{\partial C}}$$
 
## Documents
 
- [Single-species Langmuir validation](Langmuir-single-species-validation#English)
- [Multi-species Langmuir validation](Langmuir-multi-species-validation#English)
## Quick links
 
- 📦 [crates.io](https://crates.io/crates/chrom-rs)
- 📖 [docs.rs](https://docs.rs/chrom-rs)
- 🐛 [Issues](https://github.com/biface/chromatography/issues)
- 📋 [Changelog](https://github.com/biface/chromatography/blob/master/CHANGELOG.md)
## Milestones
 
| Version | Description | Status |
|---------|-------------|--------|
| [v0.1.0 · Core Engine](https://github.com/biface/chromatography/milestone/1?closed=1) | Physics, Euler + RK4 solvers, benchmarks, visualization | ✅ [released](https://github.com/biface/chromatography/releases/tag/v0.1.0) |
| [v0.2.0 · Application Layer](https://github.com/biface/chromatography/milestone/2?closed=1) | CLI, JSON/YAML config, first crates.io publication | ✅ [released](https://github.com/biface/chromatography/releases/tag/v0.2.0) |
| [v0.3.0 · Domain & Context](https://github.com/biface/chromatography/milestone/3?closed=1) | `Column`, `MobilePhase`, `Sample`, `Detector`, `ComputeContext` | ✅ [released](https://github.com/biface/chromatography/releases/tag/v0.3.0) |
| [v0.4.0 · Scientific Ground](https://github.com/biface/chromatography/milestone/4?closed=1) | Scientific validation framework, three physical bug fixes | ✅ [released](https://github.com/biface/chromatography/releases/tag/v0.4.0) |
| v0.4.1 · Acid Test | Multi-species validation (Ascorbic/Erythorbic, Glucose/Fructose), CI clippy `--all-targets` cleanup | ✅ [released](https://github.com/biface/chromatography/releases/tag/v0.4.1) |
| v1.0.0 · Stable Release | Stable public API, complete documentation, coverage ≥ 80 % | 🔵 planned |
 
---
 
<a name="French"></a>
# chrom-rs (Version française)
 
[🇬🇧 English](#English) | 🇫🇷 Français
 
---
 
chrom-rs est une crate Rust pour la simulation de procédés de chromatographie liquide basés sur l'isotherme d'adsorption de Langmuir. Elle fournit des solveurs numériques (Euler explicite et RK4), une interface CLI, une configuration JSON/YAML, et un cadre de validation scientifique.
 
$$\frac{\partial C}{\partial t} + \sigma(C)\, u_e \frac{\partial C}{\partial z} = 0$$
 
$$\sigma(C) = \frac{1}{1 + F_e \frac{\partial \bar{C}}{\partial C}}$$
 
## Documents
 
- [Validation Langmuir mono-espèce](Langmuir-single-species-validation#French)
- [Validation Langmuir multi-espèces](Langmuir-multi-species-validation#French)
## Liens rapides
 
- 📦 [crates.io](https://crates.io/crates/chrom-rs)
- 📖 [docs.rs](https://docs.rs/chrom-rs)
- 🐛 [Issues](https://github.com/biface/chromatography/issues)
- 📋 [Changelog](https://github.com/biface/chromatography/blob/master/CHANGELOG.md)
## Jalons
 
| Version | Description | Statut |
|---------|-------------|--------|
| [v0.1.0 · Core Engine](https://github.com/biface/chromatography/milestone/1?closed=1) | Physique, solveurs Euler + RK4, benchmarks, visualisation | ✅ [publiée](https://github.com/biface/chromatography/releases/tag/v0.1.0) |
| [v0.2.0 · Application Layer](https://github.com/biface/chromatography/milestone/2?closed=1) | CLI, config JSON/YAML, première publication crates.io | ✅ [publiée](https://github.com/biface/chromatography/releases/tag/v0.2.0) |
| [v0.3.0 · Domain & Context](https://github.com/biface/chromatography/milestone/3?closed=1) | `Column`, `MobilePhase`, `Sample`, `Detector`, `ComputeContext` | ✅ [publiée](https://github.com/biface/chromatography/releases/tag/v0.3.0) |
| [v0.4.0 · Scientific Ground](https://github.com/biface/chromatography/milestone/4?closed=1) | Cadre de validation scientifique, trois corrections physiques | ✅ [publiée](https://github.com/biface/chromatography/releases/tag/v0.4.0) |
| v0.4.1 · Acid Test | Validation multi-espèces (Ascorbique/Érythorbique, Glucose/Fructose), nettoyage CI clippy `--all-targets` | ✅ [publiée](https://github.com/biface/chromatography/releases/tag/v0.4.1) |
| v1.0.0 · Stable Release | API publique stable, documentation complète, couverture ≥ 80 % | 🔵 prévu |
