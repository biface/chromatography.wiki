# Analyse de la performance des codes de calcul

`chrom-rs` simule une séparation chromatographique : comment un mélange d'espèces chimiques se sépare en pics distincts en traversant une colonne, selon la force avec laquelle chaque espèce s'adsorbe sur la phase stationnaire (l'isotherme de Langmuir).

Cette note explore quelques éléments d'analyse numérique qui ont fait l'objet de questionnements ou de décisions d'architecture lors de la conception de `chrom-rs`. En particlier :

 * Nous utilisons deux modèles de données pour le modèle à une espece et le modèle à plusieurs espèces ; ce choix d'architecture est-il une simple décision d'architecture logicielle ou est-ce utile pour la performance de la résolution des équations différentielles ?
 * Le solver de Runge-Kutta est réptuté pour son efficacité numérique et sa meilleure stabilité numérique que le solver de Euler explicite ; qu'en est-il réellement ?
 * Le coût de l'inversion matricielle $O(n^3)$ est théoriquement dominant dans la résolution des équations différentielles ; qu'est-il réellement dans `chrom-rs` ?
 * L'accès au parallélisme est réalisé via la bibliothèque `rayon` pour les calculs parallèles, il est mis en oeuvre pour un seuil d'opérations à exécuter ; est-ce sensible et est-ce utile ?

## Introduction

Avant d'aborder les aspects numériques de `chrom-rs`, nous allons revenir sur quelques éléments à la fois de l'analyse numérique et des outils utilisés pour les jeux de tests de `chrom-rs`.

### L'équation fondamentale du modèle de Langmuir et sa discrétisation

Le bilan de matière d'une espèce $i$ dans la colonne combine convection et
adsorption :

$$
\frac{\partial C_i}{\partial t} + \frac{1-\varepsilon}{\varepsilon}
\frac{\partial \bar q_i}{\partial t} + u \frac{\partial C_i}{\partial z} = 0
$$

où $\bar q_i$ est la quantité adsorbée à l'équilibre, donnée par l'isotherme
de Langmuir compétitive à laquelle `chrom-rs` ajoute un terme linéaire :

$$
\bar q_i(C) = \lambda_i C_i + \bar N_i \frac{\tilde K_i C_i}{1 + \sum_k \tilde K_k C_k}
$$

$\tilde K_i$ est la constante d'affinité de l'espèce $i$, $\bar N_i =
(1-\varepsilon) N_i$ sa capacité de saturation pondérée par la porosité, et
le dénominateur commun $D = 1 + \sum_k \tilde K_k C_k$ porte toute la
compétition : plus les autres espèces occupent de sites, plus $\bar q_i$
plafonne bas. C'est cette non-linéarité couplée qui interdit toute solution
fermée dès que $n_{\text{espèces}} > 1$.

On élimine $\bar q_i$ du bilan par dérivation en chaîne,
$\partial \bar q_i/\partial t = \sum_j M_{ij}\, \partial C_j/\partial t$, où
$M = \partial \bar q/\partial C$ est le jacobien de l'isotherme. Le bilan se
réécrit alors sous forme matricielle :

$$
(I + F_e M) \frac{\partial C}{\partial t} = -u \frac{\partial C}{\partial z}
\qquad\Longrightarrow\qquad
\frac{\partial C}{\partial t} = -u\,(I + F_e M)^{-1} \frac{\partial C}{\partial z}
$$

avec $F_e = (1-\varepsilon)/\varepsilon$ le rapport de phase. L'inversion de
$(I + F_e M)$ n'est donc pas un détail d'implémentation : c'est la
traduction directe, dans le solveur, du couplage entre espèces porté par
$D$. C'est également la raison pour laquelle une bibliothèque d'algèbre
linéaire dense (`nalgebra`) apparaît dans le chemin chaud du calcul — et
donc la raison pour laquelle la troisième question de cette note se pose.

La discrétisation spatiale, en différences amont (upwind) sur un maillage de
$n_{\text{points}}$ volumes finis, transforme cette équation aux dérivées
partielles en un système d'équations différentielles ordinaires couplées —
une par point spatial, par espèce :

$$
\frac{dC_{k}}{dt} = -u\,(I + F_e M)^{-1}\, \frac{C_k - C_{k-1}}{\Delta z}
$$

C'est ce système, une fois discrétisé en espace, qu'il reste à intégrer en
temps. La question du choix de l'intégrateur — et de ce que ce choix coûte —
est l'objet du reste de cette note.

### Le tableau de Butcher

Un intégrateur de Runge-Kutta explicite à $s$ étages avance d'un pas $h$ en
évaluant $s$ fois la fonction de droite $f$, à des points intermédiaires
combinés selon deux jeux de coefficients :

$$
k_i = f\left(y_n + h \sum_{j<i} a_{ij} k_j,\ t_n + c_i h\right)
$$

$$
y_{n+1} = y_n + h \sum_{i=1}^{s} b_i k_i
$$

Le triplet $(A, b, c)$ résume entièrement la méthode et se présente sous
forme de tableau :

$$
\left[\begin{array}{c|c} c & A \\ \hline{} & b^\top \end{array}\right]
$$

Euler explicite en est le cas le plus simple, $s=1$ ; RK4 classique en est le
cas à quatre étages implémenté dans `rk4.rs`. Les deux tableaux sont donnés
en détail plus loin, au moment où ils servent effectivement à quelque
chose : ce même tableau permet de dériver, sans hypothèse supplémentaire, à
la fois la fonction de stabilité $R(z)$ de chaque méthode (question 2) et le
nombre d'appels à `compute_physics` par pas — c'est-à-dire son coût
(question 1). Le tableau de Butcher n'est donc pas ici un objet décoratif :
c'est le point de passage obligé entre la définition mathématique de la
méthode et son comportement mesuré.

### Les outils `criterion` et `valgrind`

Deux outils, aux garanties différentes, ont servi à produire les chiffres de
cette note. `criterion` mesure un temps d'horloge murale (wall-clock),
statistiquement traité : intervalles de confiance, détection des valeurs
aberrantes, rejet des mesures instables. Cette rigueur a une portée précise
qu'il faut garder à l'esprit : elle garantit la précision *à l'intérieur*
d'une session de mesure, sur la machine et dans les conditions du moment —
elle ne garantit rien sur ce que donnerait la même mesure une semaine plus
tard, ou sur une autre machine. C'est une distinction qui a son importance
pratique, comme on le verra plus loin.

`valgrind`, via `iai-callgrind`, mesure autre chose : non pas un temps, mais
un nombre d'instructions exécutées, en simulant le CPU plutôt qu'en
chronométrant son exécution réelle. La mesure est déterministe — deux
exécutions identiques du même binaire donnent le même chiffre, à
l'instruction près, indépendamment du bruit d'ordonnancement ou de la charge
de la machine. Ce comportement a une contrepartie technique directe sur le
profil de compilation utilisé pour les benchmarks : `debug = true` et `strip
= false` sont requis dans `Cargo.toml`, faute de quoi `valgrind` perd la
correspondance entre adresses et symboles et échoue silencieusement.

Les deux outils ne mesurent donc pas la même chose et ne se substituent pas
l'un à l'autre : `criterion` donne le temps réel, sensible à tout ce qui
touche la machine (cache, allocation, ordonnanceur) ; `valgrind` donne un
compte d'instructions, insensible à cela mais aveugle aux effets mémoire
réels. Utilisés ensemble, ils permettent de distinguer un écart qui vient de
la structure de l'algorithme (visible dans les deux) d'un écart qui vient
de la machine ou du moment de la mesure (visible dans `criterion` seul).
