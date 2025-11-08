# Pregunta 2: Constrained-Capacity K-Means

## Definiciones

- $X={x_1​,x_2​,...,x_n​}$: conjunto de datos.

- $K$: número de clusters.

- $C_k$​: centroide del cluster k.

- $ML=\{(i,j)\}$: conjunto de paras de índices *must-link*.

- $CL={(i,j)}$: conjunto de pares de índices *cannot-link*.

- $\text{capmax}$​, $\text{capmin}$​: capacidades máximas y mínimas por cluster.

- $G_{ML}$​: grafo cuyos nodos son puntos y las aristas representan *must-link* (agrupados como componentes conexas).

```
Constrained-Capacity_K-Means(X, K, ML, CL, capmin, max_iter):
  C = {c1, ..., cK} #Inicializa los centroides aleatoriamente
  Repetir
      Inicializa Pk = ∅ para k = 1...K
      para cada grupo G en ML:
          Calcula centroide del grupo g = promedio(x_i ∈ G)
          Encuentra cluster k* = argmin_k d(g, c_k)
          Si tamaño(Pk*) + |G| ≤ Cmax y no viola CannotLink:
              Asigna todos los x_i ∈ G a Pk*
          Sino:
              Busca cluster alternativo que minimice d(g, c_k)
              Si no existe cluster válido:
                   Marca conflicto → resolver reasignando puntos con menor costo global
      fin para
      
      para k de 1 a K hacer
          Si |Pk| ≥ Cmin:
              Para cada dimensión j:
                  ck,j = (Σ_{xi ∈ Pk} xi,j) / |Pk|
          Sino:
              Fusionar cluster k con el más cercano o redistribuir sus puntos
      fin para
  hasta que no cambien los centroides o se alcance el máximo de iteraciones
```

Paso de asignación modificado:

- Antes de asignar un punto o grupo, se verifica:
  
  - Capacidad: `|Pk| + |G| ≤ Cmax`
  
  - Restricciones cannot-link: ningún miembro de G está en el mismo clúster que un punto con el cual tenga restricción cannot-link.

Manejo de conflictos:

- Si no hay clúster válido, se aplican estrategias de:
  
  - Reasignación de grupos pequeños con penalización mínima.
  
  - En última instancia, permitir una violación mínima de capacidad o restricción, anotada para análisis posterior.

 Paso de actualización:

- Se recalculan centroides solo para clústeres válidos.

- Los que quedan bajo capacidad mínima se fusionan o redistribuyen.










