# Telecom Customer Churn Prediction

*🇬🇧 English first · 🇪🇸 Español más abajo*

Predicting which customers of the telecom operator **Interconnect** are likely to cancel, so the marketing team can reach high-risk customers with retention offers *before* they leave.

## Business problem
Acquiring customers is far more expensive than retaining them. Interconnect wanted an early-warning system to flag customers at high risk of churning, turning churn from something measured after the fact into something the business can act on in advance.

## Objective
Build a classification model that predicts the probability of cancellation. Primary metric: **AUC-ROC** (target ≥ 0.88); secondary: accuracy.

## Data
Four sources merged into one customer-level table: **contract** (type, dates, charges), **personal** (demographics), **internet** and **phone** (services contracted).

## Approach
- Merged the four sources, standardized columns and fixed data types.
- Treated missing values in context (absent services = not contracted; missing `total_charges` for new customers imputed as zero).
- Engineered features such as customer tenure and number of services.
- Chose AUC-ROC as the primary metric given the moderate class imbalance.
- Trained and compared Logistic Regression, Random Forest and CatBoost.

## Results
| Model | AUC-ROC | Accuracy |
|---|---|---|
| Logistic Regression | 0.84 | 0.74 |
| Random Forest | 0.86 | 0.77 |
| **CatBoost (selected)** | **0.89** | **0.79** |

The final CatBoost model reached **AUC-ROC 0.89**, exceeding the 0.88 target.

## Key findings
The strongest churn drivers were **tenure** (newer customers churn more), **contract type** (month-to-month churns far more than 1–2 year contracts), **monthly charges** (higher cost, higher churn) and **payment method** (electronic-check users churn more).
**So what:** retention should prioritize new, month-to-month, electronic-check customers, and test incentives toward longer contracts and automatic payment.

## Tools
`Python` · `pandas` · `scikit-learn` · `CatBoost` · `Matplotlib`

---

# 🇪🇸 Predicción de Churn de Clientes de Telecom

Predecir qué clientes de la operadora de telecomunicaciones **Interconnect** tienen probabilidad de cancelar, para que el equipo de marketing llegue a los clientes de alto riesgo con ofertas de retención *antes* de que se vayan.

## Problema de negocio
Adquirir clientes es mucho más caro que retenerlos. Interconnect quería un sistema de alerta temprana para detectar clientes con alto riesgo de cancelar, convirtiendo el churn en algo accionable de forma anticipada.

## Objetivo
Construir un modelo de clasificación que prediga la probabilidad de cancelación. Métrica principal: **AUC-ROC** (objetivo ≥ 0.88); secundaria: exactitud.

## Datos
Cuatro fuentes integradas en una tabla a nivel cliente: **contrato** (tipo, fechas, cargos), **personal** (demográficos), **internet** y **teléfono** (servicios contratados).

## Enfoque
- Integré las cuatro fuentes, homologué columnas y corregí tipos de datos.
- Traté los ausentes según contexto (servicios ausentes = no contratados; `total_charges` faltante en clientes nuevos imputado en cero).
- Creé variables como antigüedad del cliente y número de servicios.
- Elegí AUC-ROC como métrica principal por el desbalance moderado de clases.
- Entrené y comparé Regresión Logística, Random Forest y CatBoost.

## Resultados
| Modelo | AUC-ROC | Exactitud |
|---|---|---|
| Regresión Logística | 0.84 | 0.74 |
| Random Forest | 0.86 | 0.77 |
| **CatBoost (seleccionado)** | **0.89** | **0.79** |

El modelo final CatBoost alcanzó **AUC-ROC 0.89**, superando el objetivo de 0.88.

## Hallazgos clave
Los principales impulsores del churn fueron la **antigüedad** (los clientes nuevos cancelan más), el **tipo de contrato** (mes a mes cancela mucho más que 1–2 años), los **cargos mensuales** (a mayor costo, mayor churn) y el **método de pago** (quienes pagan con cheque electrónico cancelan más).
**Implicación:** la retención debe priorizar clientes nuevos, mes a mes y de cheque electrónico, y probar incentivos hacia contratos largos y pago automático.

## Herramientas
`Python` · `pandas` · `scikit-learn` · `CatBoost` · `Matplotlib`
