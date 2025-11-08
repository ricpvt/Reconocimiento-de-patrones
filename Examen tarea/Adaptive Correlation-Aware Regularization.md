# Pregunta 1: Adaptive Correlation-Aware Regularization

Queremos una función de perdida que utilice L1 o L2 dependiendo de la correlación entre las características. Entre mayor la correlación, es mejor usar L2 por la estabilidad, mientras que para baja correlación es mejor usar L1 para que esas características se vayan a 0. 

Sea:

- $X \in \mathbb R^m$: La matriz de datos.

- $w\in \mathbb R^d$: El vector de pesos.

Definimos una variable $c_i$ la cual nos indique la correlación de la característica $i$ con respecto al resto:

$$
c_i=\cfrac{1}{d-1}\sum_{i=1}^{d} | Corr(X)_{ij} |
$$

donde $Corr(X)\in[-1,1]$

Con esto podemos hacer una función de penalización que use L1 si la característica es independiente ($c_i \approx 0$) y L2 si la característica esta muy relacionada con el resto ($c_i \approx 1$):

$$
R(w,X)=\lambda \sum_{i=1}^{d} (1-c_i)|w_i| + c_iw_i^2
$$

donde $\lambda > 0$ es el parámetro de regularización global.

## Derivación del gradiente de $R(w,X)$

$$
\cfrac{\partial R(X, w)}{w_i}=\lambda ((1-c_i) sign(w_i) + 2c_iw_i^2)
$$

## Análisis de la función $R(w, X)$

Esta función de penalización usa tanto L1 como L2, pero bajo ciertas condiciones obtenemos que se comporta como L1 o L2 exclusivamente:

- Si $c_i = 0$

$$
\lambda \sum_{i=1}^{d} |w_i|=\lambda||w||_1
$$

- Si $c_i=1$

$$
\lambda \sum_{i=1}^{d} w_i^2 = \lambda ||w||_2^2
$$






















