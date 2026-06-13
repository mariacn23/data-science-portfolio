# Video Game Sales Analysis

*🇬🇧 English first · 🇪🇸 Español más abajo*

Identifying the patterns that make a video game successful, to help the online store **Ice** plan its next ad-campaign cycle. A consumer-behavior project combining exploratory analysis, correlation and statistical hypothesis testing.

## Business problem
With a limited marketing budget, Ice needs to bet on the platforms, genres and regions most likely to produce hits. The goal was to turn historical sales and review data into a clear, evidence-based strategy.

## Objective
Find the drivers of commercial success (platform, genre, reviews, ESRB rating, region) and validate key assumptions with statistical tests.

## Data
**16,713 games** across 12 fields: name, platform, release year, genre, regional sales (NA/EU/JP/Other), critic and user scores, and ESRB rating.

## Approach
- Cleaned the data: standardized columns, fixed types, converted `"TBD"` user scores to `NaN`, kept missing review scores as `NaN` to avoid bias.
- Built a `total_sales` feature and focused on the representative **2000–2015** window.
- Analyzed platform life cycles, the review-vs-sales correlation, and regional preferences.
- Ran two **Welch's t-tests** to validate assumptions about user ratings.

## Key findings
**Platform life cycle** — platforms live ~10 years and peak ~5 years after launch (PS2, DS, Wii). **PS4 and Xbox One were rising toward 2017**, PS4 strongest.
**Reviews vs. sales (PS4)** — **critic scores** correlate moderately with sales (r ≈ 0.41); **user scores** show essentially none (r ≈ −0.03).
**Regional preferences** — NA: X360/PS2/Wii (strong Xbox); EU: PlayStation-dominated; JP: portables (DS/3DS) + PlayStation, **Xbox ~0%**.
**Hypothesis tests** — user ratings *Xbox One vs PC* are **significantly different** (p < 0.05; PC higher, 7.06 vs 6.52); *Action vs Sports* genres show **no significant difference** (p = 0.115).

## Business recommendation
Prioritize PS4 and Xbox One for 2017, weight **critic reviews** (not user reviews) when forecasting demand, and **tailor catalog and marketing by region** — console-first for the West, portable-first for Japan.

## Tools
`Python` · `pandas` · `Matplotlib` / `Seaborn` · `SciPy` (hypothesis testing)

---

# 🇪🇸 Análisis de Ventas de Videojuegos

Identificar los patrones que hacen exitoso a un videojuego, para ayudar a la tienda en línea **Ice** a planear su siguiente ciclo de campaña publicitaria. Un proyecto de comportamiento del consumidor que combina análisis exploratorio, correlación y pruebas de hipótesis.

## Problema de negocio
Con un presupuesto de marketing limitado, Ice necesita apostar por las plataformas, géneros y regiones con más probabilidad de generar éxitos. El objetivo fue convertir datos históricos de ventas y reseñas en una estrategia clara y basada en evidencia.

## Objetivo
Encontrar los impulsores del éxito comercial (plataforma, género, reseñas, clasificación ESRB, región) y validar supuestos clave con pruebas estadísticas.

## Datos
**16,713 juegos** en 12 campos: nombre, plataforma, año, género, ventas regionales (NA/EU/JP/Otros), puntuaciones de críticos y usuarios, y clasificación ESRB.

## Enfoque
- Limpié los datos: homologué columnas, corregí tipos, convertí los `"TBD"` de user_score a `NaN`, y mantuve las reseñas ausentes como `NaN` para evitar sesgos.
- Creé la variable `total_sales` y me enfoqué en la ventana representativa **2000–2015**.
- Analicé los ciclos de vida de plataformas, la correlación reseñas-ventas y las preferencias regionales.
- Apliqué dos **pruebas t de Welch** para validar supuestos sobre las calificaciones de usuarios.

## Hallazgos clave
**Ciclo de vida de plataformas** — viven ~10 años y alcanzan su pico ~5 años tras el lanzamiento (PS2, DS, Wii). **PS4 y Xbox One venían en ascenso hacia 2017**, PS4 la más fuerte.
**Reseñas vs. ventas (PS4)** — las **reseñas de críticos** correlacionan moderadamente con ventas (r ≈ 0.41); las de **usuarios** prácticamente nada (r ≈ −0.03).
**Preferencias regionales** — NA: X360/PS2/Wii (Xbox fuerte); EU: dominio de PlayStation; JP: portátiles (DS/3DS) + PlayStation, **Xbox ~0%**.
**Pruebas de hipótesis** — las calificaciones *Xbox One vs PC* son **significativamente distintas** (p < 0.05; PC más alta, 7.06 vs 6.52); *Acción vs Deportes* **no muestran diferencia significativa** (p = 0.115).

## Recomendación de negocio
Priorizar PS4 y Xbox One para 2017, dar peso a las **reseñas de críticos** (no de usuarios) al estimar la demanda, y **adaptar catálogo y marketing por región** — consola para Occidente, portátil para Japón.

## Herramientas
`Python` · `pandas` · `Matplotlib` / `Seaborn` · `SciPy` (pruebas de hipótesis)
