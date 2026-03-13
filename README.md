# telecom-analysis ConnectaTel: Análisis de Comportamiento y Segmentación de Usuarios

## 🎯 Objetivo del Proyecto
El objetivo principal de este proyecto es analizar los patrones de consumo de los clientes de **ConnectaTel** para identificar segmentos de usuarios basados en su actividad y demografía, determinando la efectividad de los planes **Básico** y **Premium**.

## 📊 Datasets Utilizados
* **`users`**: Datos demográficos y tipo de plan.
* **`usage`**: Registros de consumo de llamadas y mensajes.

## 🛠️ Etapas del Análisis
1. **Limpieza y Preprocesamiento**: Tratamiento de nulos (MAR), corrección de tipos de datos y manejo de valores "sentinel" en edad.
2. **EDA (Análisis Exploratorio)**: Visualización de distribuciones y comparación de métricas de consumo por plan mediante histogramas y Boxplots.
3. **Segmentación**: Clasificación de usuarios por edad y niveles de uso (Bajo, Medio, Alto) mediante funciones personalizadas de Pandas.
4. **Identificación de Outliers**: Análisis técnico mediante el método de Rango Intercuartílico (IQR).

## 💡 Hallazgos Principales
* **Inexistencia de Segmentación por Plan**: Los usuarios del plan Premium se comportan de manera casi idéntica a los del plan Básico. No hay un incremento significativo en el uso de minutos o mensajes a pesar del costo mayor.
* **Segmento Dorado**: Los adultos de entre 20 y 55 años representan el motor de la empresa, pero el segmento de adultos mayores (>55) es considerablemente activo y fiel.
* **Power Users (Outliers)**: Se identificaron clientes que consumen hasta 155 minutos al mes. Estos no son errores, sino usuarios valiosos que ponen a prueba la infraestructura.

## 🚀 Cómo ejecutar
1. Clona el repositorio.
2. Asegúrate de tener instaladas las dependencias: `pip install pandas matplotlib seaborn`.
3. Ejecuta el archivo `.ipynb` en Jupyter Notebook o VS Code.

---
*Proyecto realizado como parte de la formación en análisis de datos.*
