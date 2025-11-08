# Pregunta 3: Data Leakage

Data leakage es uno de los problemas más sutiles en ML. Algunas formas son obvias, otras extremadamente difíciles de detectar.

## Leakage temporal

- **Definición**: Ocurre cuando se utilizan datos futuros para predecir datos anteriores.

- **Ejemplo**: Entrenar un modelo para predecir el precio de las acciones de una empresa con datos de 2015-2020 y predecir datos de 2014.

- **Problema**: El modelo aprende relaciones entre las características que en el escenario real no existen.

- **Detección**: Validar el orden temporal de los datos al hacer la división de datos train y test.

- **Prevención**: No incluir variables que dependan del orden temporal o hacer las divisiones tomando la fecha en cuenta (que los datos del conjunto train sean anteriores a los datos del conjunto test).

## Leakage por preprocesamiento

- **Definición**: Sucede al hacer escalado, imputación o selección de características antes de dividir los datos.

- **Ejemplo**: Normalizar todos los datos usando StandardScaler antes de dividir los datos.

- **Problema**: La media y la desviación estándar del conjunto se modifican incorrectamente.

- **Detección**: Revisar hay algún transformador se ajusto a los datos antes de dividirlos.

- **Prevención**: Ajustar los transformadores solo con datos de entrenamiento.

## Leakage por Target Encoding

- **Definición**: Ocurre cuando se calcula el Target Encoding usando todos los datos de la variable objetivo.

- **Ejemplo**: Hacer target encoding usando y en lugar de y_train.

- **Problema**: El modelo se aprende los datos del conjunto test ya que hay correlación directa.

- **Detección**: Revisar la correlación de los datos codificados con el target.

- **Prevención**: Hacer el encoding con los datos de entrenamiento.

## Leakage por features con información futura

- **Definición**: Ocurre al usar información de características que en el problema real, se obtiene después de la predicción.

- **Ejemplo**: Predecir "tiempo estimado" usando "hora de llegada".

- **Problema**: El modelo aprende información que no es posible obtener antes de la predicción.

- **Detección**: Revisar si existen características que dependan de resultados futuros.

- **Prevención**: Verificar que todas las variables de entrada se puedan generar antes de la predicción.

## Leakage por duplicación de registros

- **Definición**: Ocurre cuando hay datos iguales tanto el en conjunto de entrenamiento como en el validación.

- **Ejemplo**: Datos con mismo valor o parecidos en ambos conjuntos de datos.

- **Problema**: El modelo aprende datos del conjunto de validación.

- **Detección**: Buscar duplicados.

- **Prevención**: Eliminar los duplicados antes de dividir o usar id únicos para cada registro. 

## Leakage por estratificación incorrecta

- **Definición**: Ocurre cuando el conjunto de entrenamiento no tiene datos suficientes para predecir los de validación por un desbalance de clases.

- **Ejemplo**: Que los datos de entrenamiento solo usen una clase la cual no este presente en el target de validación.

- **Problema**: El modelo aprende de una forma sesgada.

- **Detección**: Verificar el balance de clases en el target de entrenamiento y validación.

- **Prevención**: Dividir por grupos.

### Checklist para detectar leakage

| #      | Verificación                       | Descripción                                                                                | Cómo Detectarlo                                              | Acción Correctiva                                                |
| ------ | ---------------------------------- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------ | ---------------------------------------------------------------- |
| **1**  | **Orden del pipeline**             | ¿Se realizó `train_test_split` antes de cualquier preprocesamiento o selección?            | Revisar el orden de ejecución de `fit()` en transformadores. | Dividir los datos primero; luego aplicar transformaciones.       |
| **2**  | **Preprocesamiento aislado**       | ¿Los escaladores, imputadores o normalizadores se ajustan solo con datos de entrenamiento? | Ver si se usó `fit()` en el dataset completo.                | Incluir transformadores dentro de un `Pipeline` de `sklearn`.    |
| **3**  | **Codificación del target**        | ¿Se usó el target de test para codificar categorías o calcular medias?                     | Inspeccionar si el *encoding* usa toda la columna `y`.       | Usar *target encoding* con *cross-validation* o solo en `train`. |
| **4**  | **Información temporal**           | ¿Alguna variable contiene datos del futuro (e.g., fechas, resultados, eventos futuros)?    | Revisar metadatos o timestamps.                              | Eliminar variables generadas después del evento objetivo.        |
| **5**  | **Duplicación o solapamiento**     | ¿Existen registros idénticos o muy similares entre train y test?                           | Comparar hashes o similitud coseno entre instancias.         | Eliminar duplicados antes del split.                             |
| **6**  | **Estratificación adecuada**       | ¿Se separan correctamente los datos por entidad (usuario, paciente, cliente)?              | Revisar si un mismo ID aparece en train y test.              | Usar `GroupKFold` o `LeaveOneGroupOut`.                          |
| **7**  | **Selección de características**   | ¿Se seleccionaron variables usando todo el dataset (antes del split)?                      | Revisar el lugar donde se ejecuta `fit` del selector.        | Mover la selección de features dentro del pipeline o fold.       |
| **8**  | **Generación de datos sintéticos** | ¿Se aplicó oversampling o SMOTE antes del split?                                           | Revisar el orden del preprocesamiento.                       | Generar datos sintéticos solo en el conjunto de entrenamiento.   |
| **9**  | **Correlaciones sospechosas**      | ¿Alguna variable tiene correlación muy alta con el target (>0.95)?                         | Calcular `corr(X, y)` o `mutual_info`.                       | Investigar y posiblemente eliminar esas variables.               |
| **10** | **Validación cruzada limpia**      | ¿Los folds de CV están libres de fugas entre train y val?                                  | Revisar si hay *data leakage* entre folds.                   | Usar `Pipeline` + `cross_val_score` de sklearn.                  |
