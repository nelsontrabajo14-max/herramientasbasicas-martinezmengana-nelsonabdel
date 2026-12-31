# Análisis de ventas minoristas: 2024 y 2025

**Autor:** Nelson Abdel Martinez Mengana  
**Curso:** Herramientas básicas para el Análisis de Datos  
**Cohorte:** 186376

## Objetivo

Analizar cómo evolucionaron las ventas netas mensuales entre 2024 y 2025 y comparar categorías y descuentos en febrero, mayo y septiembre. El proyecto busca identificar diferencias interanuales y describir patrones que puedan orientar preguntas posteriores.

## Datos y alcance

El [CSV original](data/raw/ventas_retail_2024_2025_descarga.csv) contiene 15.015 registros y 11 columnas sobre pedidos, fechas, categorías, canales, regiones, cantidades, precios, descuentos y ventas netas. Según su autor, el dataset fue generado con inteligencia artificial; es sintético y no representa ventas reales. No se cuenta con un enlace externo de origen ni con una moneda documentada, por lo que los importes se expresan en unidades monetarias.

Tras eliminar 15 filas duplicadas quedan 15.000 registros. Los valores faltantes de categoría y método de pago se completan con «Sin especificar».

## Procedimiento y resultados

En el [notebook de análisis](notebooks/analisis_ventas.ipynb) se importan los datos con pandas, se revisan tipos, nulos, duplicados y rangos numéricos, se convierten fechas y se normalizan categorías. Luego se crean tres visualizaciones: ventas mensuales por año; categorías en meses seleccionados; y comparación de ventas y descuentos por categoría.

Las ventas netas suman 1.027.263,65 en 2024 y 1.006.055,34 en 2025: una disminución aproximada del 2,06 %. El análisis es descriptivo; ni las causas de las variaciones ni su aplicación a un negocio real pueden deducirse de estos datos.

## Ejecución

En Google Colab, abrir el notebook, subir el CSV desde el panel **Archivos** y ejecutar las celdas en orden. Los archivos subidos a Colab son temporales. En una instalación local con Python, Jupyter, pandas, NumPy, Matplotlib y Seaborn, ejecutar el notebook desde `notebooks/` o desde la raíz del proyecto.

## Dashboard

**Pendiente:** la consigna solicita un dashboard interactivo en Power BI. El trabajo se realizó en macOS, donde Power BI Desktop no dispone de una versión nativa, y no se contó con otro acceso a Power BI. Por ello, aún no se dispone del archivo `.pbix` ni de capturas; consultar las [indicaciones para completarlo](dashboard/README.md).

## Fuentes

- Documentación: [pandas](https://pandas.pydata.org/docs/), [Matplotlib](https://matplotlib.org/stable/contents.html) y [Seaborn](https://seaborn.pydata.org/).
- Imágenes: gráficos elaborados para este proyecto a partir del CSV; pueden verse en el [notebook](notebooks/analisis_ventas.ipynb).
