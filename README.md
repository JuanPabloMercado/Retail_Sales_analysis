# **Retail Sales Analysis: Pipeline de Inteligencia de Negocio**

## **Resumen del Proyecto**

Este proyecto demuestra la construcción de un **pipeline analítico robusto** completo, enfocado en transformar datos de ventas minoristas dispersos en inteligencia de negocio estratégica. El objetivo es proporcionar *insights* accionables sobre el comportamiento del consumidor, la eficiencia de los canales de pago y el rendimiento de las categorías de productos a través de una metodología basada en Python, SQL y visualización.

## **🛠 Stack Tecnológico y Metodología**

El proyecto valida la competencia en el ciclo de vida del análisis de datos, desde la limpieza hasta la comunicación de resultados.

| Herramienta | Rol en el Proyecto | Robustez Demostrada |
| :---- | :---- | :---- |
| **Python/Pandas** | Ingesta de Datos, Limpieza (manejo de nulos con imputación estadística), Transformación y Feature Engineering (cálculo de unit\_price). | **Ingeniería de Datos** para garantizar la calidad del dato. |
| **SQLite (in-memory)** | Carga del *dataset* unificado y modelado relacional. | Dominio de **SQL** para consultas complejas (JOIN, GROUP BY, agregaciones) en un entorno de base de datos relacional. |
| **Matplotlib/Seaborn** | Visualización de los resultados de las consultas SQL. | **Comunicación Analítica** efectiva de las hipótesis de negocio. |

## **Valor Práctico y Resultados Clave**

El valor práctico de este análisis se centra en la optimización de recursos y la toma de decisiones basada en la evidencia:

1. **Validación de Hipótesis de Precio:** Se confirmó la **disparidad de precio unitario** por categoría (ej., Tecnología vs. Vestimenta), permitiendo optimizar las estrategias de *merchandising* y precios.  
2. **Perfilación de Clientes por Pago:** Análisis de la correlación entre el método de pago (Credit Card, Cash) y variables demográficas (age, gender), crucial para la **segmentación de marketing**.  
3. **Rendimiento Geográfico:** Identificación de las categorías de mayor impacto en cada **Centro Comercial (shopping\_mall)** para una asignación de inventario eficiente.

## **Estructura del Repositorio**

| Archivo/Carpeta | Descripción |
| :---- | :---- |
| analysis/inn\_datos.ipynb | **Código fuente principal.** Contiene el pipeline ETL, las consultas SQL y todas las visualizaciones. |
| data/ | Contiene los archivos originales: sales\_data.csv y customer\_data.csv. |
| docs/fundamentacion\_proyecto.md | **Informe Ejecutivo completo.** Documentación detallada del proyecto (Problemática, Objetivos, Hipótesis, Impacto Empresarial). |

## **Cómo Ejecutar el Proyecto.**

1. Clona este repositorio.  
2. Asegúrate de tener Python, Pandas, Matplotlib, Seaborn y SQLite instalados.  
3. Abre el archivo analysis/inn\_datos.ipynb en Jupyter Notebook o VS Code.  
4. Ejecuta las celdas secuencialmente para replicar el pipeline completo.