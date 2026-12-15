![PNS](https://raw.githubusercontent.com/pns-mam/mi2/main/logo-pns.png)

## MAM3

# Mathématiques de l'ingénieur.e 2
# 2018-19
# Exam CC no. 2

**Durée 1H30. Tous les exercices sont indépendants.
Le barème prévisionnel est indiqué pour chaque exercice.
Documents autorisés : une feuille de notes de cours recto-verso manuscrite.**

# Exercice 1 (4 points)

Sur l'espace

$$\ell^2=\{X=(x_n)_n \in \mathbf{R}^\mathbf{N}\ |\ \sum_{n=0}^\infty|x_n|^2<\infty\}$$

muni de son produit scalaire

$$(X|Y) = \sum_{n=0}^\infty x_n y_n,$$

on définit $G = \{X=(x_n)_n \in \ell^2\ |\ 2x_0-x_2= 0\}$.

## 1.1

Montrer que $G$ est un sous-espace vectoriel fermé de $\ell^2$.

Soit $k \geq 3$ fixé, et soit
$X_k=(\underbrace{1,\dots,1}_{k \text{ fois}},0,0,\dots) \in \ell^2$.

## 1.2

Déterminer le projeté orthogonal de $X_k$ sur $G$.

## 1.3

En déduire la distance de $X_k$ à $G$.

# Exercice 2 (6 points)

Sur $\mathrm{L}^2([0,1])$ muni de son produit scalaire

$$(f|g) = \int_0^1 f(t)g(t)\,\mathrm{d}t,$$

on note $D$ la droite
vectorielle engendrée par $f_0 : t \mapsto \sqrt{t}$, $D = \mathrm{Vect}\{f_0\}$.

## 2.1

Montrer que $D$ est un sous-espace vectoriel fermé de $\mathrm{L}^2([0,1])$.

## 2.2

Soit $f \in \mathrm{L}^2([0,1])$ la fonction définie sur $[0,1]$ par
$f(t)=t$. Déterminer le projeté orthogonal de $f$ sur $D$.

## 2.3

Déduire de la question précédente
la distance de $f$ à la droite $D$.

## 2.4

Orthonormaliser la famille $\{\sqrt{t},t\}$.

# Exercice 3 (4 points)

Résoudre le problème d'optimisation

$$\begin{array}{l}
  \min \int_{-1}^1 |1-at-b e^t|^2\,\mathrm{d}t\\
  (a,b) \in \mathbf{R}^2
\end{array}$$

# Exercice 4 (6 points)

Soit $f:\mathbf{R}\to \mathbf{R}$, définie par
$f(t)=|t|$ sur $[-\pi,\pi]$ et prolongée à tout $\mathbf{R}$ par $2\pi$-périodicité.

## 4.1

Donner l'expression de la série de Fourier de $f$
sur la base hilbertienne des polynômes trigonométriques.

## 4.2

En déduire la somme de la série

$$\sum_{p \geq 0} \frac{1}{(2p+1)^2} \cdot$$

## 4.3

En déduire également la somme de la série

$$\sum_{p \geq 0} \frac{1}{(2p+1)^4} \cdot$$

