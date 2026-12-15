![PNS](https://raw.githubusercontent.com/pns-mam/mi2/main/logo-pns.png)

## MAM3

# Mathématiques de l'ingénieur.e 2
# 2018-19
# Exam CC no. 1

__Durée 1H30. Tous les exercices sont indépendants.
Le barème prévisionnel est indiqué pour chaque exercice.
Documents autorisés : une feuille de notes de cours recto-verso manuscrite.__

## Exercice 1 (3 points)
Montrer que l'application $f : \mathbf{R}^2 \to \mathbf{R}^3$ définie par
$$ f(x_1,x_2) := \left[ \begin{array}{c}
  x_1x_2\exp(x_1)-x_2^2\\
  x_2^2\cos(x_1-x_2^2)\\
  x_1+x_2
 \end{array} \right] $$
est dérivable et donner l'expression de sa dérivée.

## Exercice 2 (4 points)
### 2.1
Montrer que l'application $f : \mathbf{R}^n \to \mathbf{R}$ définie par
$$ f(x) := \ln(1+\|x\|^2) $$
est dérivable et donner l'expression de son gradient. La norme désigne la norme
euclidienne sur $\mathbf{R}^n$,
$$ \|x\|=(|x_1|^2+\cdots+|x_n|^2)^{1/2}. $$

### 2.2
Montrer que $\nabla f$ est également dérivable et donner
l'expression du hessien de $f$.

## Exercice 3 (6 points)
### 3.1
Mettre l'équation différentielle
$$ \dot{x}(t)=x(t)-1 $$
sous la forme $\dot{x}(t)=f(t,x(t))$ avec $f:\mathbf{R}^2 \to \mathbf{R}$ que l'on précisera.

### 3.2
Étant donné $(t_0,x_0) \in \mathbf{R}^2$,
justifier que l'équation différentielle
$$ \dot{x}(t)=x(t)-1,\quad x(t_0)=x_0, $$
possède une unique solution maximale.

### 3.3
Déterminer la solution maximale de l'équation différentielle
$$ \dot{x}(t)=x(t)-1,\quad x(0)=1. $$

### 3.4
On considère l'équation différentielle
$$ \dot{x}(t)=x(t)-1,\quad x(0)=2. $$
Justifier que sa solution maximale est toujours strictement supérieure à $1$,
et déterminer cette solution maximale.

## Exercice 4 (7 points)
On rappelle que $\ell^p$, l'ensemble des suites réelles de puissance $p$-ième
sommable, est défini comme suit :
$$ \ell^p := \{(x_k)_k \in \mathbf{R}^\mathbf{N}\ |\ \sum_{k=0}^\infty |x_k|^p < \infty \},\quad
   1 \leq p \leq \infty. $$

### 4.1
Montrer qu'on définit une norme sur $\ell^1$ en posant
$$ \|(x_k)_k\|_1 = \sum_{k=0}^\infty |x_k|. $$

### 4.2
La suite $(x_k)_k$ de terme général $x_k=1/(k+1)$, $k \in \mathbf{N}$,
appartient-elle à $\ell^1$ ? À $\ell^2$ ? Qu'en déduit-on ?

### 4.3
On définit la suite $(X_n)_n \in (\ell^1)^\mathbf{N}$ en posant
$$ X_n := (\underbrace{1,\dots,1}_{n \text{ fois}},0,0,0,\dots), $$
c'est à dire en posant
$$ \begin{eqnarray*}
  X_0 &:=& (0,0,0,0,0,\dots),\\
  X_1 &:=& (1,0,0,0,0,\dots),\\
  X_2 &:=& (1,1,0,0,0,\dots),\\
  X_3 &:=& (1,1,1,0,0,\dots),\\
      & \vdots
\end{eqnarray*} $$
Justifier que, pour tout $n \in \mathbf{N}$, $X_n$ appartient effectivement à $\ell^1$.

### 4.4
Pour $n \in \mathbf{N}$, calculer $\|X_{n+1}-X_n\|_1$.
La suite $(X_n)_n$ est-elle de Cauchy dans $\ell^1$ ?
La suite $(X_n)_n$ converge-t-elle dans $\ell^1$ ?
