# Análisis comercial y de rentabilidad — Global Superstore

**Autor:** Iñaki Celorrio  
**Curso:** Herramientas básicas para el Análisis de Datos  
**Cohorte:** No especificada por el curso.

## Objetivo del proyecto

Este proyecto analiza el desempeño comercial y la rentabilidad de Global Superstore, con el objetivo de identificar patrones de ventas, comportamiento de productos y factores asociados a los resultados económicos del negocio.

## Dataset

Se utilizó el dataset [Global Superstore — Kaggle](https://www.kaggle.com/datasets/shekpaul/global-superstore), de Chandra Shekhar. El análisis se concentra en la hoja Orders, que contiene 51.290 registros y 24 columnas originales, correspondientes al período 2011–2014.

## Metodología y herramientas

El trabajo se desarrolló en tres etapas:

- **Python:** mediante Pandas, Matplotlib y Seaborn se realizó la carga, auditoría, limpieza y preparación de los datos, junto con el análisis exploratorio y la construcción de cuatro visualizaciones.
- **Power BI:** se creó un dashboard interactivo de dos páginas con tres indicadores principales, cinco visualizaciones y filtros globales por fecha, mercado, región, segmento y categoría.
- **GitHub:** se utilizó para organizar, documentar y publicar los archivos del proyecto.

Durante la preparación se revisaron valores nulos, duplicados, tipos de datos, consistencia de fechas y posibles valores atípicos. También se generaron variables derivadas para facilitar el análisis.

## Principales resultados

El análisis identificó ventas totales por 12.642.501,91 y un beneficio neto de 1.467.457,29, con un margen de beneficio del 11,61%.

Technology fue la categoría con mayores ventas. Copiers presentó el mayor beneficio neto entre las subcategorías, mientras que Tables registró un resultado neto negativo. También se observó una asociación entre los niveles elevados de descuento y una mayor proporción de registros con pérdidas.

El análisis temporal mostró una tendencia general creciente de ventas y beneficios, con valores más elevados durante los cuartos trimestres.

## Archivos del proyecto

- [Dataset original](data/raw/Global%20Superstore.xls)
- [Dataset preparado](data/processed/global_superstore_preparado.csv)
- [Notebook de análisis en Python](notebooks/Global_superstore_analisis.ipynb)
- [Dashboard de Power BI](dashboard/Global%20Superstore%20-%20Analisis%20comercial%20y%20rentabilidad.pbix)
- [Capturas del dashboard](dashboard/capturas/)

## Referencias

- [Dataset original — Kaggle](https://www.kaggle.com/datasets/shekpaul/global-superstore)
- [Pandas — Documentación oficial](https://pandas.pydata.org/docs/)
- [Matplotlib — Documentación oficial](https://matplotlib.org/stable/)
- [Seaborn — Documentación oficial](https://seaborn.pydata.org/)
- [Microsoft Power BI — Documentación oficial](https://learn.microsoft.com/es-es/power-bi/)

Las visualizaciones y capturas incluidas fueron elaboradas para este proyecto. No se utilizaron imágenes externas.
