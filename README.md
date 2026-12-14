# Experimento A/B: Optimización de una landing page

Evaluamos un experimento A/B realizado con 40.000 usuarios expuestos a dos versiones de una página de inicio (landing page), identificadas como A y B. El objetivo es determinar qué versión genera mejores resultados para el negocio, considerando tanto la tasa de conversión como el gasto promedio de los usuarios que se convierten en clientes.

El análisis combina exploración de datos, pruebas estadísticas y visualizaciones para evaluar el desempeño de ambas versiones y formular recomendaciones basadas en evidencia.

# Objetivo del proyecto

- Comparar el gasto promedio de los usuarios convertidos entre las versiones A y B.
- Identificar qué versión genera una mayor tasa de conversión.
- Evaluar la relación entre las fuentes de tráfico y la conversión.
- Analizar si existen diferencias en la conversión según el tipo de usuario (nuevo o recurrente).
- Utilizar pruebas estadísticas para determinar si las diferencias observadas son significativas.
- Recomendar qué versión de la landing page debería implementar el negocio.

# Dataset utilizado

`landing_experiment.csv`: contiene información de 40.000 usuarios expuestos a las dos versiones de la landing page durante un experimento A/B realizado entre el 1 y el 28 de enero de 2026.

El dataset incluye las siguientes variables:

- `user_id`: identificador único del usuario.
- `date`: fecha de exposición a la página.
- `landing`: versión de la página mostrada (A o B).
- `region`: región geográfica del usuario.
- `dispositivo`: dispositivo utilizado (Mobile o Desktop).
- `traffic_source`: fuente de tráfico (Email, Organic, Ads o Referral).
- `user_type`: tipo de usuario (Nuevo o Recurrente).
- `converted`: indica si el usuario realizó una conversión (1) o no (0).
- `gasto`: monto gastado por el usuario (0 si no convirtió).

# Etapas del análisis

1. **Carga y exploración:** importación de librerías, carga del dataset y exploración de variables.
2. **Validación de datos:** revisión de valores nulos, tipos de datos, identificadores únicos y categorías.
3. **Comparación del gasto promedio:** aplicación de la prueba de Levene y la prueba t de Welch para comparar el gasto de los usuarios convertidos.
4. **Comparación de tasas de conversión:** aplicación de una prueba Z de dos proporciones para evaluar las diferencias entre las versiones A y B.
5. **Análisis de fuentes de tráfico:** aplicación de chi-cuadrado y V de Cramér para evaluar la relación entre el canal de adquisición y la conversión.
6. **Segmentación por tipo de usuario:** análisis de la relación entre usuarios nuevos y recurrentes y su comportamiento de conversión.
7. **Visualización:** elaboración de gráficos para respaldar los resultados estadísticos.
8. **Insight ejecutivo:** síntesis de los hallazgos y formulación de recomendaciones para el negocio.

# Principales hallazgos

⚠️ **Calidad de los datos**

- El dataset contiene 40.000 registros y 9 columnas.
- No se identificaron valores nulos ni problemas en los tipos de datos.
- Los 40.000 identificadores de usuario son únicos.
- Las variables categóricas contienen las categorías esperadas.
- Los grupos están distribuidos de manera equilibrada: 19.982 usuarios en la versión A y 20.018 en la versión B.

🧪 **Experimento A/B: gasto promedio**

Comparamos el gasto promedio de los usuarios que realizaron una conversión en cada versión de la landing page.

- Landing A: 2.512 usuarios convertidos, con un gasto promedio de **61,09**.
- Landing B: 3.194 usuarios convertidos, con un gasto promedio de **68,75**.
- Diferencia: **7,66 adicionales por usuario convertido**, aproximadamente un 12,5% más en la versión B.

Aplicamos la prueba de Levene para evaluar la igualdad de varianzas. Como el resultado fue significativo (p < 0,001), utilizamos una prueba t de Welch.

- Estadístico t: -9,48.
- Valor p: p < 0,001.

La diferencia en el gasto promedio es estadísticamente significativa. Los usuarios que convirtieron en la landing B gastaron más que aquellos que convirtieron en la landing A.

🎯 **Experimento A/B: tasa de conversión**

Evaluamos si existían diferencias estadísticamente significativas en la proporción de usuarios que realizaron una conversión.

- Landing A: 12,57% de conversión (2.512 de 19.982 usuarios).
- Landing B: 15,96% de conversión (3.194 de 20.018 usuarios).
- Diferencia: **3,39 puntos porcentuales**, equivalente a un incremento relativo aproximado del 27% en la versión B.

Aplicamos una prueba Z de dos proporciones:

- Estadístico Z: -9,67.
- Valor p: p < 0,001.

La diferencia es estadísticamente significativa. La landing B genera una mayor tasa de conversión que la landing A.

Además, al combinar la tasa de conversión con el gasto promedio, encontramos que el ingreso por usuario expuesto fue aproximadamente:

- Landing A: 7,68.
- Landing B: 10,97.

Esto refuerza la ventaja económica de la versión B.

🌐 **Segmentación por fuente de tráfico**

Analizamos la relación entre la fuente de tráfico y la conversión mediante una prueba de chi-cuadrado.

- Valor chi-cuadrado: 8,66.
- Valor p: 0,034.
- V de Cramér: 0,015.

Encontramos una asociación estadísticamente significativa entre la fuente de tráfico y la conversión, aunque su magnitud es muy pequeña.

Las tasas de conversión por canal son:

- Email: 14,99%.
- Ads: ligeramente superior a la de Organic y Referral.
- Referral: 13,88%.
- Organic: 13,79%.

Organic concentra el mayor volumen de usuarios (17.987) y conversiones (2.480), pero esto se explica principalmente por su volumen de tráfico y no por una tasa de conversión superior.

La diferencia entre los canales es pequeña, por lo que no sería recomendable modificar la estrategia de adquisición basándose únicamente en estos resultados.

👤 **Segmentación por tipo de usuario**

Evaluamos si existe una relación entre el historial del usuario (nuevo o recurrente) y su probabilidad de conversión.

- Usuarios nuevos: 14,36% de conversión (3.738 conversiones).
- Usuarios recurrentes: 14,09% de conversión (1.968 conversiones).

Aplicamos una prueba de chi-cuadrado:

- Valor chi-cuadrado: 0,51.
- Valor p: 0,474.
- V de Cramér: 0,004.

No encontramos evidencia estadística suficiente para afirmar que exista una asociación entre el tipo de usuario y la conversión.

Aunque los usuarios nuevos representan un mayor volumen de conversiones, esto se debe principalmente a que constituyen el grupo más numeroso de la muestra.

💡 **Recomendaciones de negocio**

- Implementar la landing B como versión principal, dado que presenta una mayor tasa de conversión y un mayor gasto promedio entre los usuarios convertidos.
- Mantener la mezcla actual de fuentes de tráfico hasta contar con evidencia más sólida sobre diferencias relevantes en su desempeño.
- Evaluar el rendimiento de Email y Ads considerando también sus costos de adquisición, ya que sus tasas de conversión son ligeramente superiores.
- No priorizar estrategias de marketing diferenciadas por tipo de usuario basándose en la conversión, dado que no encontramos diferencias estadísticamente significativas.
- Investigar qué elementos de diseño, contenido, oferta o llamada a la acción explican el mejor desempeño de la landing B.
- Continuar realizando experimentos A/B para optimizar otros elementos de la experiencia del usuario.

# Herramientas utilizadas

- **Python:** pandas, NumPy.
- **Visualización:** Matplotlib, Seaborn.
- **Estadística:** SciPy (prueba de Levene, prueba t de Welch y chi-cuadrado), statsmodels (prueba Z de dos proporciones).
- **Entorno:** Jupyter Notebook.

# Cómo ejecutar el notebook

Se necesita Python 3 y Jupyter Notebook o JupyterLab.

Instalar las dependencias con:

```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels jupyter
```

Para ejecutar el análisis:

1. Descargar o clonar este repositorio.
2. Instalar las dependencias.
3. Descargar el archivo `landing_experiment.csv` y colocarlo en la ruta `/datasets/landing_experiment.csv`, o modificar la ruta de lectura en el notebook.
4. Abrir el archivo `.ipynb` en Jupyter Notebook.
5. Ejecutar las celdas en orden.
