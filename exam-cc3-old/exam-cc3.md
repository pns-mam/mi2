![PNS](https://raw.githubusercontent.com/pns-mam/mi2/main/logo-pns.png)

## MAM3

# Mathématiques de l'ingénieur.e 2
# 2018-19
# Exam CC no. 3

**Durée 2H00. Tous les exercices sont indépendants.
Le barème prévisionnel est indiqué pour chaque exercice.
Documents autorisés : une feuille de notes de cours recto-verso manuscrite.**

# Exercice 1 (4 points)

Montrer que l'application $f : \mathbf{R}^3 \to \mathbf{R}^2$ définie par

$$f(x_1,x_2,x_3) := \left[ \begin{array}{c}
  (x_1+x_2)\exp(x_2-x_3)\\
  x_3\sin(x_1^2+x_2^2)
  \end{array} \right]$$

est dérivable et donner l'expression de sa dérivée. (Le symbole $\exp$
désigne l'exponentielle.)

# Exercice 2 (5 points)

Soit $f:\mathbf{R}\to \mathbf{R}$, définie par $f(t)=\pi/2-|t|$ sur $[-\pi,\pi[$, et prolongée par
$2\pi$-périodicité à tout $\mathbf{R}$.

## 2.1

Donner l'expression de la série de Fourier de $f$
sur la base hilbertienne des polynômes trigonométriques.

## 2.2

En appliquant Dirichlet en un instant $t$ bien choisi,
déterminer la somme de la série

$$\sum_{p \geq 0} \frac{1}{(2p+1)^2} \cdot$$

## 2.3

En appliquant Parseval, déterminer la somme de la série

$$\sum_{p \geq 0} \frac{1}{(2p+1)^4} \cdot$$

# Exercice 3 (5 points)

On cherche les distributions $S$ dans $\mathscr{D}'(\mathbf{R})$ qui vérifient

$$xS'=T_{x}
 \tag{1}$$

où $T_x$ désigne la distribution régulière telle que
$\langle T_x,\varphi\rangle= \int_\mathbf{R}x\varphi(x)\,\mathrm{d}x$.

## 3.1

Calculer $xT_1$ (où $T_1$ désigne la distribution régulière
associée à la fonction constante égale à $1$).

## 3.2

En déduire que $S \in \mathscr{D}'(\mathbf{R})$ est solution de (1) si et
seulement si

$$x(S-T_x)'=0.$$

## 3.3

En déduire que $S \in \mathscr{D}'(\mathbf{R})$ est solution de (1) si et
seulement si

$$(S-T_x-cT_H)' = 0$$

où $H=1_{\mathbf{R}_+}$ désigne la fonction de Heaviside, et où $c \in \mathbf{R}$ est
une constante.

## 3.4

En déduire l'ensemble des solutions de (1) dans $\mathscr{D}'(\mathbf{R})$.

# Exercice 4 (6 points)

On considère le problème avec conditions aux limites
*périodiques* suivant : trouver $u \in \mathscr{C}^2([0,1])$ telle que

$$-u''(t)+u(t) = f(t),\quad t \in ]0,1[,$$

$$u(0)=u(1),\quad u'(0)=u'(1),$$

où $f$ est une fonction donnée de $\mathscr{C}^0([0,1])$.

## 4.1

On définit

$$H := \{ u \in \mathrm{H}^1(]0,1[)\ |\ u(0)=u(1) \}.$$

Montrer que $H$ est un sous-espace vectoriel
fermé de $\mathrm{H}^1(]0,1[)$ comme noyau d'une forme
linéaire continue que l'on précisera.

## 4.2

On déduit de la question précédente que $H$,
muni du produit scalaire de $\mathrm{H}^1(]0,1[)$, est également un espace de Hilbert.
Montrer que toute solution ("forte") $u$ de ce problème
est également solution ("faible") de l'équation suivante : quel que soit $v \in H$,

$$(u|v)_{H^1} = \int_0^1 fv\,\mathrm{d}t.$$

## 4.3

Montrer qu'on a existence et unicité de solution faible dans $H$.

## 4.4

Montrer que la solution faible vérifie, au sens des distributions,
l'équation suivante dans $\mathscr{D}'(]0,1[)$ :

$$ -(T_u)''+T_u = T_f.$$

## 4.5

On déduit de la question précédente que la solution est de
classe $\mathscr{C}^2$ sur $[0,1]$ et qu'elle vérifie, pour tout $t \in ]0,1[$,
l'équation

$$-u''(t)+u(t) = f(t).$$

Montrer finalement que cette solution faible est aussi solution forte.
