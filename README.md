# Análisis y Segmentación de Clientes — ConnectaTel

## Objetivo del Proyecto
Analizar el comportamiento de consumo y el perfil demográfico de los clientes de **ConnectaTel** para identificar patrones de uso, evaluar valores atípicos, segmentar la base de usuarios por edad y nivel de actividad, y generar recomendaciones comerciales accionables para optimizar la oferta de planes.

---

## Datasets Utilizados
El análisis parte de tres tablas originales consolidadas en un perfil único por cliente (`user_profile`, con 3,999 registros finales):

* **`users.csv`** (4,000 filas, 8 columnas): Información demográfica y contractual de los clientes (`user_id`, `age`, `plan`, entre otras).
* **`usage.csv`** (40,000 filas, 6 columnas): Registros detallados de actividad en llamadas, mensajes y minutos utilizados.
* **`plans.csv`** (2 filas, 8 columnas): Condiciones y características de los planes disponibles (`Basico` y `Premium`).

---

## Etapas del Análisis Realizado

1. **Exploración y Limpieza de Datos:** Revisión de dimensiones iniciales, valores nulos, tipos de datos y duplicados.
2. **Consolidación de Tablas:** Agregación del consumo por usuario (`usage_agg`) y unión con los datos demográficos y de planes (`user_profile`).
3. **Análisis Estadístico y Detección de Outliers:** Cálculo de métricas descriptivas y límites mediante rango intercuartílico (IQR) para llamadas (`10.50`), mensajes (`11.50`) y minutos (`61.86`), conservando los valores altos por representar actividad real de los usuarios.
4. **Segmentación de Clientes:**
   * **Por nivel de uso (`grupo_uso`):** Clasificación en *Bajo uso* (`768` clientes), *Uso medio* (`2,943` clientes) y *Alto uso* (`279` clientes).
   * **Por edad (`grupo_edad`):** Clasificación en *Joven* (`< 30`), *Adulto* (`< 60`) y *Adulto Mayor* (`>= 60`).
5. **Visualización de Datos:** Gráficos de distribución de los segmentos creados y análisis comparativo por plan.
6. **Insight Ejecutivo:** Síntesis de hallazgos clave, impacto de los patrones extremos y recomendaciones estratégicas para el negocio.

---

## Cómo Ejecutar el Notebook (Google Colab)

1. Abre [Google Colab](https://colab.research.google.com/).
2. Selecciona **Archivo > Abrir cuaderno** (o **Subir cuaderno**) y carga el archivo `.ipynb` desde este repositorio.
3. Asegúrate de cargar los archivos de datos (`users.csv`, `usage.csv` y `plans.csv`) en el entorno de Colab o ajustar las rutas de lectura en las primeras celdas.
4. Ejecuta todas las celdas en orden desde **Entorno de ejecución > Ejecutar todas**.

---

## Guía Breve de Reproducción

* **Librerías necesarias:** `pandas`, `numpy`, `matplotlib` y `seaborn` (ya vienen preinstaladas en Google Colab).
* **Orden de ejecución:** Ejecuta el cuaderno de arriba hacia abajo sin saltar bloques, ya que cada paso depende de las transformaciones y columnas creadas en la etapa anterior.
