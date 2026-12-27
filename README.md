# Limpieza y análisis de ventas

Limpieza, consolidación y análisis exploratorio (EDA) de ventas semanales de
productos de limpieza en seis áreas de México, de enero de 2022 a julio de 2023.
Proyecto con empresa aliada del programa Científico de Datos de EBAC.

## Qué incluye

| Archivo | Contenido |
|---|---|
| `01_limpieza_consolidacion.ipynb` | Limpia cinco tablas (una de ventas y cuatro de dimensiones) y las une en un solo dataset |
| `02_EDA_visualizacion.ipynb` | Distribución, tendencia, correlaciones, regiones y valores atípicos |
| `graficos/` | Visualizaciones en PNG |
| `datos/` | Carpeta para los archivos de entrada, que no se publican |

## Decisiones de limpieza

- **Doble conteo:** se excluye `TOTAL AUTOS SCANNING MEXICO`, que es el total nacional y no una región.
- **Duplicados por las uniones:** se eliminan las filas repetidas que genera el cruce con segmentos.
- **Texto:** se quitan espacios y saltos de línea, y se corrige un prefijo `9` erróneo en 11 descripciones.
- **Precio unitario:** queda vacío en los 72 registros con cero unidades vendidas.

El resultado tiene 101,012 registros y 24 columnas.

## Hallazgos

- El segmento BLEACH (cloro) concentra el 43 % de los registros y la mayor parte de las ventas en todas las áreas.
- Las áreas 2 y 5 suman el 42 % de las ventas.
- Enero–junio de 2023 vendió 10 % más que el mismo periodo de 2022, con pico en mayo de ambos años.
- El 9.9 % de los registros genera el 62.6 % de las ventas.

![Ventas por área](graficos/ventas_por_area.png)

**Limitación:** los datos de 2023 llegan solo hasta el 17 de julio.

**Anonimización:** el nombre de la marca se sustituyó por "MARCA A".

## Cómo ejecutarlo

```bash
pip install -r requirements.txt
jupyter notebook
```

Coloca los archivos indicados en `datos/README.md` y ejecuta los notebooks en orden.

## Herramientas

Python, pandas, NumPy, Matplotlib, Seaborn y Jupyter.
