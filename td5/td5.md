![PNS](https://raw.githubusercontent.com/pns-mam/mi2/main/logo-pns.png)

## MAM3

# Mathématiques de l'ingénieur.e 2
# 2026-27
# TD 5 - Séries de Fourier

## Exercice 1 (Fonction $\zeta$ de Riemann)

Soit
$$ \zeta(s) = \sum_{n \geq 1} \frac{1}{n^s},\ s \in ]1,+\infty[. $$
Calculer $\zeta(2)$, $\zeta(4)$ et $\zeta(6)$.

NB. Le calcul de $\zeta(2)$ est connu sous le nom de [problème de Bâle](https://fr.wikipedia.org/wiki/Problème_de_Bâle).
[L'hypothèse de Riemann](https://fr.wikipedia.org/wiki/Hypothèse_de_Riemann) fait partie des plus célèbres conjectures en mathématique.

```python
import numpy as np
from numpy import pi as pi
s = 2.
N = 1000
zeta = 0.
for n in range(N, 0, -1):
    zeta = zeta + 1./n**s
print(f'zeta({s}) ~ {zeta}')
print(pi**s/zeta)
```

```
zeta(2.0) ~ 1.6439345666815597
6.003647956020601
```

## Exercice 2
Soit $f \in \mathbf{R}^\mathbf{R}$, paire et $2\pi$-périodique définie par
$f(x)=\pi-2x$ sur $[0,\pi[$.

### 2.1
Donner l'expression de la série de Fourier de $f$
sur la base hilbertienne des polynômes trigonométriques.

### 2.2
Indiquer la nature de la convergence de la série de
Fourier de $f$.

### 2.3
En déduire
$$ \sum_{p \geq 0} \frac{1}{(2p+1)^2}\ \text{et}\ 
   \sum_{p \geq 0} \frac{1}{(2p+1)^4}\cdot$$

```python
s = 2.
N = 100
sum = 0.
for n in range(N, -1, -1):
    sum = sum + 1./(2*n+1)**s
print(f'somme(s={s}) ~ {sum}')
print(pi**s/sum)
```

```
somme(s=2.0) ~ 1.2312253228313517
8.016083017520309
```

## Exercice 3
Soit $f \in \mathbf{R}^\mathbf{R}$ $2\pi$-périodique définie par 
$f(x)=e^{ax}$ sur $[0,2\pi[$ ($a \neq 0$).

### 3.1
Donner l'expression de la série de Fourier de $f$
sur la base hilbertienne des polynômes trigonométriques.

### 3.2
Indiquer la nature de la convergence de la série de
Fourier de $f$.

### 3.3
En déduire
$$ \sum_{n \geq 1} \frac{a}{a^2+n^2}\cos nx\ \text{et}\ 
   \sum_{n \geq 1} \frac{n}{a^2+n^2}\sin nx. $$

### 3.4
En déduire également
$$ \sum_{n \geq 1} \frac{1}{(a^2+n^2)^2}\ \text{et}\ 
   \sum_{n \geq 1} \frac{n^2}{(a^2+n^2)^2} \cdot $$
(Rappel : $\mathrm{ch}\,x=(e^x+e^{-x})/2$ et $\mathrm{sh}\,x=(e^x-e^{-x})/2$.)

## Exercice 4
Soit $E$ l'ensemble des (classes de) fonctions
mesurables $x:[0,1] \to \mathbf{R}$ telles que
$$ \int_{[0,1]} \frac{|x(t)|^2}{t}\,\mathrm{d}t < \infty. $$

### 4.1
Montrer que $E$ est un espace vectoriel
contenant les fonctions continues qui sont nulles et dérivables à l'origine.

### 4.2
Montrer que
$$ (x|y) = \int_{[0,1]} \frac{x(t)y(t)}{t}\,\mathrm{d}t $$
définit un produit scalaire sur $E$.

### 4.3
On note $(P_n)_{n \geq 1}$ le SON obtenu par
orthonormalisation de $\mathbf{R}[X] \backslash \mathbf{R}$. Calculer $P_i$,
$i=1,\dots,3$.
