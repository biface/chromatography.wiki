<a name="English"></a>
# chrom-rs (English version)
 
🇬🇧 English | [🇫🇷 Français](#French)
 
---
 
chrom-rs is a Rust crate for simulating liquid chromatography processes based on the Langmuir adsorption isotherm. It provides numerical solvers (Forward Euler and RK4), a CLI, JSON/YAML configuration, and a scientific validation framework.
 
$$\frac{\partial C}{\partial t} + \sigma(C)\, u_e \frac{\partial C}{\partial z} = 0$$
 
$$\sigma(C) = \frac{1}{1 + F_e \frac{\partial \bar{C}}{\partial C}}$$
 
## Documents
 
- [Single-species Langmuir validation](Langmuir-single-species-validation#English)
- [Multi-species Langmuir validation](Langmuir-multi-species-validation#English) *(v0.4.x)*
## Quick links
 
- 📦 [crates.io](https://crates.io/crates/chrom-rs)
- 📖 [docs.rs](https://docs.rs/chrom-rs)
- 🐛 [Issues](https://github.com/biface/chromatography/issues)
- 📋 [Changelog](https://github.com/biface/chromatography/blob/master/CHANGELOG.md)
## Milestones
 
| Version | Description | Status |
|---------|-------------|--------|
| v0.1.0 · Core Engine | Physics, Euler + RK4 solvers, benchmarks, visualization | ✅ released |
| v0.2.0 · Application Layer | CLI, JSON/YAML config, first crates.io publication | ✅ released |
| v0.3.0 · Domain & Context | `Column`, `MobilePhase`, `Sample`, `Detector`, `ComputeContext` | ✅ released |
| v0.4.0 · Scientific Ground | Scientific validation framework, three physical bug fixes | ✅ released |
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
- [Validation Langmuir multi-espèces](Langmuir-multi-species-validation#French) *(v0.4.x)*
## Liens rapides
 
- 📦 [crates.io](https://crates.io/crates/chrom-rs)
- 📖 [docs.rs](https://docs.rs/chrom-rs)
- 🐛 [Issues](https://github.com/biface/chromatography/issues)
- 📋 [Changelog](https://github.com/biface/chromatography/blob/master/CHANGELOG.md)
## Jalons
 
| Version | Description | Statut |
|---------|-------------|--------|
| v0.1.0 · Core Engine | Physique, solveurs Euler + RK4, benchmarks, visualisation | ✅ publiée |
| v0.2.0 · Application Layer | CLI, config JSON/YAML, première publication crates.io | ✅ publiée |
| v0.3.0 · Domain & Context | `Column`, `MobilePhase`, `Sample`, `Detector`, `ComputeContext` | ✅ publiée |
| v0.4.0 · Scientific Ground | Cadre de validation scientifique, trois corrections physiques | ✅ publiée |
| v1.0.0 · Stable Release | API publique stable, documentation complète, couverture ≥ 80 % | 🔵 prévu |

