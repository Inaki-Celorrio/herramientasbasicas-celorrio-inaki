# Análisis comercial y de rentabilidad — Global Superstore

**Autor:** Iñaki Celorrio  
**Curso:** Herramientas básicas para el Análisis de Datos  
**Cohorte:** No especificada por el curso 

## Objetivo del proyecto

Este proyecto analiza el desempeño comercial y la rentabilidad de Global Superstore, con el objetivo de identificar patrones de ventas, comportamiento de productos y factores asociados a los resultados económicos del negocio.

## Dataset

Se utilizó el dataset Global Superstore, obtenido de [Kaggle — Chandra Shekhar](https://www.kaggle.com/shekpaul/global-superstore). La base contiene 51.290 registros y 24 columnas originales, correspondientes al período 2011–2014.

## Metodología y herramientas

El trabajo se desarrolló en tres etapas:

- **Python:** utilizando Pandas, Matplotlib y Seaborn para importar, evaluar, limpiar y preparar los datos, realizar análisis exploratorios y construir visualizaciones.
- **Power BI:** para desarrollar un dashboard interactivo con tres indicadores principales, cinco visualizaciones y filtros por fecha, mercado, región, segmento y categoría.
- **GitHub:** para organizar, documentar y publicar los archivos del proyecto.

## Principales resultados

El análisis identificó ventas totales por 12.642.501,91 y un beneficio neto de 1.467.457,29, con un margen de beneficio del 11,61%.

Technology fue la categoría con mayores ventas. Dentro de las subcategorías, Copiers presentó el mayor beneficio neto, mientras que Tables registró un resultado neto negativo. También se observó una asociación entre los niveles elevados de descuento y una mayor proporción de registros con pérdidas.

El análisis temporal mostró una tendencia general creciente de ventas y beneficios, con valores más elevados durante los cuartos trimestres.

## Archivos del proyecto

- [Dataset original](data/raw/Global%20Superstore.xls)
- [Dataset preparado](data/processed/global_superstore_preparado.csv)
- [Notebook de Python](notebooks/analisis_global_superstore.ipynb)
- [Dashboard de Power BI](dashboard/Global%20Superstore%20-%20Analisis%20comercial%20y%20rentabilidad.pbix)
- [Capturas del dashboard](dashboard/capturas/)

Las visualizaciones y capturas fueron elaboradas para este proyecto. La fuente de los datos se encuentra enlazada en la sección Dataset.
