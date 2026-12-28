# Bases de datos NoSQL columnares con Apache Cassandra (DataStax Astra)

> **Diplomado en Machine Learning y Data Science (MLDS) — Universidad Nacional de Colombia**  
> Módulo 3 · Introducción a Big Data y bases de datos relacionales · Unidad 2 · Bases de datos NoSQL columnares

![Python](https://img.shields.io/badge/Python-informational?style=flat-square) ![cassandra-driver](https://img.shields.io/badge/cassandra--driver-informational?style=flat-square) ![pandas](https://img.shields.io/badge/pandas-informational?style=flat-square) ![numpy](https://img.shields.io/badge/numpy-informational?style=flat-square)

Unidad de bases de datos columnares: diseño orientado a consultas (*query-first design*), claves de partición y de clustering, operaciones de creación, consulta, actualización y borrado con CQL desde Python, y lectura/escritura con Pandas. El taller modela el catálogo de shows de Netflix en Astra y responde siete consultas por año, tipo, país y rating.

![Flujo de trabajo](figuras/00_flujo.png)

## Contenido

| # | Notebook | Tipo | Descripción | Colab |
|---|---|---|---|---|
| 1 | [`01_conceptos_cassandra.ipynb`](notebooks/01_conceptos_cassandra.ipynb) | Notebook | **Conceptos de Cassandra.** *Query First Design*, creación, consulta, actualización y borrado de datos con CQL. | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m3u2-nosql-cassandra/blob/main/notebooks/01_conceptos_cassandra.ipynb) |
| 2 | [`02_cassandra_python.ipynb`](notebooks/02_cassandra_python.ipynb) | Notebook | **Cassandra y Python.** Qué es Cassandra, creación de la base de datos, conexión desde Python y ejecución de consultas. | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m3u2-nosql-cassandra/blob/main/notebooks/02_cassandra_python.ipynb) |
| 3 | [`03_cassandra_pandas.ipynb`](notebooks/03_cassandra_pandas.ipynb) | Notebook | **Cassandra y Pandas.** Escritura de DataFrames en tablas de Cassandra y lectura de consultas como DataFrames. | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m3u2-nosql-cassandra/blob/main/notebooks/03_cassandra_pandas.ipynb) |
| 4 | [`04_taller2_cassandra_netflix.ipynb`](notebooks/04_taller2_cassandra_netflix.ipynb) | Tarea | **Taller 2 — catálogo de Netflix.** Shows de un año, de un tipo y año, número de shows por país y tipo, shows por año y país, y conteos de rating por país, por año y por año y país; cada consulta con su tabla diseñada a medida. | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m3u2-nosql-cassandra/blob/main/notebooks/04_taller2_cassandra_netflix.ipynb) |

## Conclusiones

- En Cassandra la tabla se diseña a partir de la consulta: una misma información se replica en varias tablas con distintas claves.
- La clave de partición determina la distribución y el rendimiento; filtrar fuera de ella exige `ALLOW FILTERING` o una nueva tabla.
- Las credenciales se cargan desde un archivo local (`token.csv`) que nunca debe versionarse.

## Documentación

| Documento | Markdown | PDF |
|---|---|---|
| Informe técnico (resultados, figuras y conclusiones) | [INFORME.md](docs/INFORME.md) | [INFORME.pdf](docs/INFORME.pdf) |
| Manual técnico (instalación, ejecución, datos, solución de problemas) | [MANUAL_TECNICO.md](docs/MANUAL_TECNICO.md) | [MANUAL_TECNICO.pdf](docs/MANUAL_TECNICO.pdf) |

## Ejecución rápida

**En Google Colab:** usa el botón *Abrir en Colab* de cada notebook en la tabla de contenido.

**En local:**

```bash
git clone https://github.com/LCastillo9806/mlds-m3u2-nosql-cassandra.git
cd mlds-m3u2-nosql-cassandra
python -m venv .venv
# Windows: .venv\Scripts\activate   |   Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

> **Credenciales:** Los notebooks leen las credenciales de DataStax Astra desde un archivo `token.csv` (columnas `Client Id` y `Client Secret`) y el *secure connect bundle* de tu base. Ninguno de estos archivos se incluye en el repositorio (están en `.gitignore`).

## Datos

| Conjunto | Fuente |
|---|---|
| netflix_titles | Catálogo público de Netflix, descargado desde el Drive del curso en el taller. |

## Créditos

- **Autor:** Luis Alberto Castillo Sanabria ([@LCastillo9806](https://github.com/LCastillo9806)).
- **Programa:** Diplomado en Machine Learning y Data Science (MLDS) — Universidad Nacional de Colombia, cohorte 2023.
- Los enunciados, plantillas y textos guía de los talleres son material del equipo docente del diplomado; los créditos originales se conservan al final de cada notebook. Las soluciones, análisis y conclusiones son del autor.

## Parte del diplomado

Índice general: [diplomado-ml-datascience-unal](https://github.com/LCastillo9806/diplomado-ml-datascience-unal). Otros repositorios del mismo módulo:

- [mlds-m3u1-sql-sqlite-pandas](https://github.com/LCastillo9806/mlds-m3u1-sql-sqlite-pandas) — SQL con SQLite y Pandas: base de datos de Fórmula 1
- [mlds-m3u3-nosql-mongodb](https://github.com/LCastillo9806/mlds-m3u3-nosql-mongodb) — Bases de datos NoSQL documentales con MongoDB
- [mlds-m3u4-dask-procesamiento-distribuido](https://github.com/LCastillo9806/mlds-m3u4-dask-procesamiento-distribuido) — Procesamiento distribuido con Dask: arreglos, DataFrames y Machine Learning
- [mlds-m3u5-spark-databricks](https://github.com/LCastillo9806/mlds-m3u5-spark-databricks) — Apache Spark y Databricks: Spark SQL, RDD y Machine Learning
- [sistema-transporte-sql-sqlite](https://github.com/LCastillo9806/sistema-transporte-sql-sqlite) — Sistema de transporte basado en SQL: modelo relacional con triggers y vistas
