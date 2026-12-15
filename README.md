# Explorando Factores de Comportamiento en NovaRetail+ (2024)

![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4c72b0)
![SciPy](https://img.shields.io/badge/SciPy-Statistics-8CAAE6?logo=scipy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

## Resumen Ejecutivo

**NovaRetail+** es una plataforma de comercio electrónico en Latinoamérica orientada a optimizar sus estrategias de **Crecimiento y Retención**. Este proyecto presenta un análisis exploratorio y correlacional sobre una base de **15,000 clientes (corte 2024)** con el objetivo de responder a la pregunta central de negocio:

> **¿Qué factores del comportamiento del cliente están más fuertemente asociados con el ingreso anual generado (`ingreso_anual`)?**

El estudio combina visualización diagnóstica y pruebas estadísticas diferenciadas según la naturaleza de cada variable, manteniendo un enfoque riguroso de **interpretación no causal** (*correlación $\neq$ causalidad*) y diferenciando entre significancia estadística y relevancia práctica en muestras grandes.

---

## Estructura del Repositorio

```text
novaretail-customer-behavior-analysis/
├── README.md                                  # Documentación ejecutiva del proyecto
└── S8 Student Version-Project-NovaRetail.ipynb # Notebook completo con código, gráficos y reporte
```

*(Nota: Por buenas prácticas de portafolio, el archivo CSV original se referencia en la ruta de entorno `/datasets/novaretail_comportamiento_clientes_2024.csv`.)*

---

## Metodología y Rigor Técnico

1. **Auditoría y Preparación de Datos:**
   - Validación de integridad sobre **15,000 registros y 12 columnas** (0 valores nulos y 0 clientes duplicados en `id_cliente`).
   - Conversión controlada de `edad` de `float64` a `int64` tras verificar ausencia de decimales.
   - Clasificación explícita de variables: 7 numéricas, 2 binarias (`miembro_premium`, `abandono`) y 2 categóricas (`region`, `tipo_dispositivo`), excluyendo `id_cliente` del modelado correlacional.
2. **Visualización Diagnóstica:**
   - **Heatmap (Pearson):** Escala simétrica centrada en cero para detectar bloques de asociación global.
   - **Scatterplots de pares clave:** Cuadrícula `2 × 2` con control de transparencia (`alpha=0.25`) para mitigar *overplotting*, priorizando pares con $r > 0.30$ y descartando un `pairplot` general por saturación visual.
3. **Evidencia Numérica por Tipo de Variable:**
   - **Numérica vs. Numérica:** Pearson ($r$) y Spearman ($\rho$) para validar consistencia lineal vs. monótona frente a asimetrías y ceros.
   - **Binaria vs. Numérica:** Correlación Punto-biserial ($r_{pb}$) acompañada de medias por grupo y *p-values*.
   - **Categórica / Binaria vs. Categórica / Binaria:** V de Cramér ($V$) complementada con tablas de contingencia porcentuales para identificar dirección.

---

## Principales Hallazgos

| Relación Analizada | Evidencia Estadística | Lectura de Negocio (No Causal) |
| :--- | :--- | :--- |
| **`compras_mes` vs. `ingreso_anual`** | $r = 0.967$, $\rho = 0.967$ | **Colinealidad estructural:** Ambas variables reflejan casi directamente el mismo fenómeno económico. |
| **`visitas_mes` vs. `ingreso_anual`** | $r = 0.337$, $\rho = 0.321$ | **Fricción en conversión:** Visitar frecuentemente no garantiza facturación; al menos el 25% registra `0` compras e ingreso `0`. |
| **`visitas_mes` vs. `gasto_publicidad_dirigida`** | $r = 0.579$, $\rho = 0.559$ | Asociación moderada-fuerte con tráfico, pero relación débil con `ingreso_anual` ($r = 0.197$). |
| **`miembro_premium` vs. `ingreso_anual`** | $r_{pb} = 0.093$ ($p = 0.0000$) | Ingreso promedio **+26.29% mayor** en premium (`44.58` vs. `35.30`) con igual frecuencia de compra (`1.22` vs. `1.20`). |
| **`miembro_premium` vs. `abandono`** | $V = 0.1202$ ($p = 0.0000$) | Tasa de abandono casi **3.9 veces menor** en premium (**4.36%** vs. **16.81%**, brecha de 12.45 pp). |
| **Demografía, Región, Dispositivo y Satisfacción** | $r < 0.06$ / $V < 0.02$ | Asociaciones prácticamente nulas con ingreso y abandono; diferencias mínimas en `satisfaccion` (`0.05` pts) carecen de impacto práctico. |

---

## Implicaciones de Negocio y Próximos Pasos

1. **Optimización del embudo de conversión:** Enfocar esfuerzos en el segmento de usuarios activos con múltiples visitas mensuales pero `ingreso_anual = 0`, priorizando la conversión sobre la simple atracción de tráfico.
2. **Experimentación controlada (A/B Testing):**
   - Auditar la atribución y rentabilidad incremental de `gasto_publicidad_dirigida` frente a ventas reales.
   - Ejecutar pilotos de conversión a `miembro_premium` para validar si la membresía impulsa causalmente la retención o responde a un efecto de autoselección.
3. **Segmentación conductual y enriquecimiento de datos:** Reemplazar criterios puramente demográficos o geográficos por segmentación conductual e incorporar variables temporales y operativas (recencia, ticket promedio desagregado de la cuota premium, soporte y entregas) para futuros modelos predictivos de *churn*.

---

## Limitaciones del Análisis

- **Correlación $\neq$ Causalidad:** Los resultados son exploratorios y no permiten atribuir efectos causales directos.
- **Corte transversal:** La ausencia de fechas impide analizar estacionalidad, cohortes o secuencia temporal de eventos.
- **Desbalance y tamaño muestral ($n = 15,000$):** Clases minoritarias (`miembro_premium`: 13.93%; `abandono`: 15.07%) y sensibilidad de los *p-values* a diferencias mínimas sin relevancia comercial.

---

## Tecnologías Utilizadas

- **Lenguaje:** Python 3
- **Manipulación y Análisis:** `pandas`, `numpy`
- **Estadística:** `scipy.stats` (`pointbiserialr`, `chi2_contingency`)
- **Visualización:** `matplotlib`, `seaborn`
- **Entorno:** Jupyter Notebook