# Nuestro Mundo Conectado

## Descripción

Este proyecto explora el crecimiento de Internet a nivel mundial y evalúa qué tan cerca estamos de un mundo completamente conectado. Usando datos reales de usuarios de internet y población mundial, se calculan tendencias históricas y se visualizan con gráficas.

## Objetivos del proyecto

- Analizar el crecimiento del número de usuarios de Internet desde 1990.
- Combinar datos de usuarios de internet con datos de población mundial.
- Calcular el porcentaje de la población mundial conectada a Internet por año.
- Determinar el año en que Internet superó el 50% de conectividad global.

## Archivos necesarios

| Archivo | Descripción |
|--------|-------------|
| `world-internet-users.csv` | Número de usuarios de Internet por año (1990–2024) |
| `historical-world-population.csv` | Estimaciones de población mundial a lo largo de la historia |
| `extension-internet-users-by-continent.csv` | Usuarios de internet por continente (extensión) |
| `extension-historical-population-by-continent.csv` | Población histórica por continente (extensión) |

## Requisitos

- Python 3.x
- pandas
- matplotlib

Instalación de dependencias:

```bash
pip install pandas matplotlib
```

## Estructura del notebook

1. **Carga de datos** — Importar y visualizar los datos de usuarios de internet.
2. **Consulta de datos** — Encontrar el año en que se superaron los 100 millones de usuarios.
3. **Datos de población mundial** — Cargar y explorar el archivo de población histórica.
4. **Combinación de datos** — Unir ambos dataframes usando una combinación izquierda por año.
5. **Cálculo del porcentaje** — Calcular qué porcentaje de la población mundial está conectada por año.
6. **Visualización** — Graficar la evolución del porcentaje de conectividad con una línea de referencia al 50%.
7. **Punto de cruce** — Identificar el primer año en que más del 50% del mundo estuvo conectado.

## Resultados principales

- En 1990 había solo 3 millones de usuarios de Internet (menos del 0.1% de la población mundial).
- En 7 años, el número de usuarios superó los 100 millones.
- Para 2019, más del 50% de la población mundial tenía acceso a Internet.
- Para 2022, más del 65% estaba conectado.

## Extensiones sugeridas

1. Determinar el año en que más del 50% de la población de un continente específico obtuvo acceso a internet por primera vez.
2. Explorar datos de uso de internet y población para una región o país de interés usando fuentes como [ourworldindata.org](https://ourworldindata.org).

## Uso en Google Colab

Si usas Google Colab, descomenta el bloque de código de carga de archivos al inicio del notebook y sube los archivos CSV cuando se solicite.
