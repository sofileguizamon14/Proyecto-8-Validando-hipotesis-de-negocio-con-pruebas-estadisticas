# Proyecto 8 - Validación de hipótesis de negocio con pruebas estadísticas

## 📌 Objetivo del proyecto

El objetivo de este proyecto es evaluar un experimento A/B realizado en la página de inicio (landing page) de una empresa de comercio electrónico, con el propósito de determinar si existen diferencias estadísticamente significativas entre dos versiones de la página: A (control) y B (prueba).

El análisis busca comparar las tasas de conversión y el gasto promedio por usuario convertido, así como identificar diferencias en el comportamiento según la fuente de tráfico y el tipo de usuario.

Los resultados permiten generar recomendaciones basadas en evidencia estadística para optimizar la experiencia de usuario y orientar las decisiones de marketing digital.

---

## 📂 Dataset utilizado

El proyecto utiliza una fuente de datos:

**`landing_experiment.csv`**

Contiene información de usuarios expuestos a las versiones A y B de una landing page, incluyendo:

- **Identificación:** ID único del usuario.
- **Fecha:** momento de exposición al experimento.
- **Versión de la página:** grupo de control A y grupo de prueba B.
- **Segmentación geográfica:** región del usuario.
- **Dispositivo:** móvil o escritorio.
- **Fuente de tráfico:** orgánico, anuncios, email y referidos.
- **Tipo de usuario:** nuevo o recurrente.
- **Conversión:** indicador binario que identifica si el usuario realizó una compra.
- **Gasto:** valor económico generado por cada usuario.

La variable `converted` se utiliza para evaluar la tasa de conversión, mientras que `gasto` permite comparar el valor económico generado por los usuarios que realizaron una compra.

---

## 🔄 Etapas del análisis

El proyecto se desarrolló siguiendo las siguientes etapas:

### 1. Carga y validación de los datos

- Carga del dataset en Python.
- Revisión de dimensiones, columnas y tipos de datos.
- Validación de registros duplicados.
- Identificación de valores faltantes e inconsistencias.
- Verificación de la distribución de usuarios entre los grupos A y B.

### 2. Comparación del gasto promedio

- Filtrado de usuarios que realizaron una conversión.
- Cálculo del gasto promedio por usuario convertido.
- Formulación de hipótesis estadísticas.
- Aplicación de pruebas estadísticas para comparar ambas versiones.
- Interpretación de los resultados y del valor p (p-value).

### 3. Análisis de la tasa de conversión

- Cálculo de la tasa de conversión para cada versión.
- Comparación de los grupos A y B.
- Formulación de hipótesis sobre diferencias en las proporciones.
- Aplicación de pruebas estadísticas para determinar si las diferencias son significativas.

### 4. Análisis por fuente de tráfico

- Evaluación de la conversión según el canal de adquisición.
- Comparación del comportamiento de los usuarios provenientes de diferentes fuentes.
- Identificación de patrones y oportunidades de optimización de marketing.

### 5. Análisis por tipo de usuario

- Comparación de las tasas de conversión entre usuarios nuevos y recurrentes.
- Evaluación del comportamiento según el historial del usuario.
- Identificación de posibles diferencias entre segmentos.

### 6. Visualización de resultados

- Construcción de gráficos comparativos.
- Visualización de tasas de conversión.
- Comparación del gasto promedio.
- Representación de resultados por fuente de tráfico y tipo de usuario.

### 7. Interpretación y recomendaciones de negocio

Finalmente, se integraron los resultados estadísticos para:

- Identificar diferencias relevantes entre las versiones de la landing page.
- Evaluar el impacto potencial en conversión y generación de ingresos.
- Reconocer oportunidades de mejora por segmento.
- Formular recomendaciones para la estrategia de marketing digital.

---

## 💻 Herramientas utilizadas

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy (pruebas estadísticas)

---

## ▶️ Cómo ejecutar el notebook

El proyecto puede ejecutarse utilizando **Google Colab** o Jupyter Notebook.

### Opción 1: Google Colab

1. Abrir el archivo `.ipynb` en Google Colab.
2. Descargar y cargar el archivo `landing_experiment.csv`.
3. Verificar que el dataset esté disponible en la ruta indicada por el notebook.
4. Ejecutar las celdas en orden, desde la carga de librerías hasta las conclusiones.

### Opción 2: Jupyter Notebook

Instalar las librerías necesarias:

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

Luego ejecutar:

```bash
jupyter notebook
```

Abrir el notebook del Proyecto 8 y ejecutar las celdas en orden.

---

## 🔁 Guía breve de reproducción

Para reproducir el análisis:

1. Descargar el dataset.
2. Colocarlo en la carpeta utilizada por el notebook.
3. Abrir el notebook del Proyecto 8 - Experimento A/B.
4. Ejecutar las celdas en orden.
5. Revisar la validación de datos, comparación de métricas y pruebas estadísticas.
6. Consultar las visualizaciones y el análisis ejecutivo para conocer los resultados y recomendaciones.

### Fuente de datos

- `landing_experiment.csv`: [Descargar dataset](https://drive.google.com/uc?export=download&id=15zGd_F-LzxCOcwNc74n_1x_o6OjAWYUV)

---

## 📊 Resultado esperado

El análisis permite evaluar el desempeño de dos versiones de una landing page mediante la comparación de tasas de conversión y gasto promedio por usuario convertido.

A través de pruebas estadísticas y análisis por segmentos, se busca determinar si existen diferencias significativas entre las versiones, identificar patrones según la fuente de tráfico y el tipo de usuario, y generar recomendaciones fundamentadas para mejorar la conversión y optimizar las estrategias de marketing digital.
