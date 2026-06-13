# Gold Recovery Prediction

*🇬🇧 English first · 🇪🇸 Español más abajo*

Predicting the **gold recovery rate** across the stages of a mining flotation process for the industrial company **Zyfra**, to support process monitoring and optimization.

## Business problem
In gold extraction, small changes in recovery efficiency at each purification stage have a large impact on yield and cost. Predicting recovery from process parameters helps anticipate underperformance and tune the process before output is lost.

## Objective
Predict recovery at the *rougher* and *final* stages, evaluated with **sMAPE** (reported as the average of both stages).

## Data
~22,700 hourly records with **87 process parameters** (metal concentrations and feed characteristics across stages), split into train and test.

## Approach
- Aligned timestamps across train, test and full datasets.
- **Validated the recovery formula** by recomputing it and comparing to the provided values (MAE ≈ 0).
- Excluded columns present in train but absent in test (process outputs) to **prevent data leakage**, modeling on the 52 shared variables.
- Median imputation computed on training data only; removed physically impossible records (concentrations near zero).
- Compared Linear Regression, Decision Tree and Random Forest with cross-validation.

## Results
**Random Forest** gave the best, most stable performance:
| Stage | sMAPE (test) |
|---|---|
| Rougher | ~10.3% |
| Final | ~9.6% |
| **Project metric (average)** | **~9.9%** |

## Key findings
- **Metal concentrations rise progressively** through the stages, as flotation physics predicts; gold concentrates most cleanly.
- Relationships are **non-linear** — tree models clearly beat linear regression.
- Particle-size distributions were **stable between train and test**, supporting a trustworthy evaluation.

## Tools
`Python` · `pandas` · `NumPy` · `scikit-learn` · `Matplotlib`

---

# 🇪🇸 Predicción de Recuperación de Oro

Predecir la **tasa de recuperación de oro** a lo largo de las etapas de un proceso de flotación minera para la empresa industrial **Zyfra**, para apoyar el monitoreo y la optimización del proceso.

## Problema de negocio
En la extracción de oro, pequeños cambios en la eficiencia de recuperación en cada etapa tienen gran impacto en el rendimiento y el costo. Predecir la recuperación a partir de parámetros del proceso permite anticipar bajo desempeño y ajustar antes de perder producción.

## Objetivo
Predecir la recuperación en las etapas *rougher* y *final*, evaluado con **sMAPE** (promedio de ambas etapas).

## Datos
~22,700 registros por hora con **87 parámetros de proceso** (concentraciones de metales y características de alimentación por etapa), divididos en train y test.

## Enfoque
- Alineé las marcas de tiempo entre train, test y full.
- **Validé la fórmula de recuperación** recalculándola y comparándola con los valores dados (MAE ≈ 0).
- Excluí columnas presentes en train pero ausentes en test (salidas del proceso) para **evitar fuga de información**, modelando con las 52 variables comunes.
- Imputación por mediana calculada solo sobre train; eliminé registros físicamente imposibles (concentraciones cercanas a cero).
- Comparé Regresión Lineal, Árbol de Decisión y Random Forest con validación cruzada.

## Resultados
**Random Forest** dio el mejor desempeño y el más estable:
| Etapa | sMAPE (test) |
|---|---|
| Rougher | ~10.3% |
| Final | ~9.6% |
| **Métrica del proyecto (promedio)** | **~9.9%** |

## Hallazgos clave
- Las **concentraciones de metales aumentan progresivamente** por etapa, como predice la física de la flotación; el oro es el que mejor se concentra.
- Las relaciones son **no lineales** — los modelos de árbol superan claramente a la regresión lineal.
- Las distribuciones de tamaño de partícula fueron **estables entre train y test**, lo que respalda una evaluación confiable.

## Herramientas
`Python` · `pandas` · `NumPy` · `scikit-learn` · `Matplotlib`
