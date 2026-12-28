# Informe técnico — Bases de datos NoSQL columnares con Apache Cassandra (DataStax Astra)

| Campo | Detalle |
|---|---|
| Autor | Luis Alberto Castillo Sanabria |
| Programa | Diplomado en Machine Learning y Data Science (MLDS) — Universidad Nacional de Colombia |
| Módulo | Módulo 3 · Introducción a Big Data y bases de datos relacionales |
| Unidad | Unidad 2 · Bases de datos NoSQL columnares |
| Periodo | 2023 |
| Repositorio | https://github.com/LCastillo9806/mlds-m3u2-nosql-cassandra |

## 1. Resumen

Unidad de bases de datos columnares: diseño orientado a consultas (*query-first design*), claves de partición y de clustering, operaciones de creación, consulta, actualización y borrado con CQL desde Python, y lectura/escritura con Pandas. El taller modela el catálogo de shows de Netflix en Astra y responde siete consultas por año, tipo, país y rating.

## 2. Objetivos

- Comprender el modelo de datos de Cassandra y el diseño orientado a consultas.
- Conectarse a un clúster gestionado (Astra) desde Python con el driver de DataStax.
- Crear tablas con claves de partición/clustering adecuadas a cada consulta.
- Integrar Cassandra con Pandas.

## 3. Metodología

El trabajo se desarrolló en notebooks de Jupyter ejecutados en Google Colab, siguiendo el flujo de la figura. Cada notebook combina explicación conceptual, código y salidas (tablas y gráficas), de modo que el análisis es reproducible.

![Figura 1](../figuras/00_flujo.png)

*Figura 1. Flujo de trabajo de la unidad (diagrama elaborado para este informe).*

Herramientas principales: `cassandra-driver`, `pandas`, `numpy`.

## 4. Desarrollo y resultados

### 4.1 Conceptos de Cassandra

**Tipo:** Notebook · **Notebook:** [`01_conceptos_cassandra.ipynb`](../notebooks/01_conceptos_cassandra.ipynb)

*Query First Design*, creación, consulta, actualización y borrado de datos con CQL.

### 4.2 Cassandra y Python

**Tipo:** Notebook · **Notebook:** [`02_cassandra_python.ipynb`](../notebooks/02_cassandra_python.ipynb)

Qué es Cassandra, creación de la base de datos, conexión desde Python y ejecución de consultas.

### 4.3 Cassandra y Pandas

**Tipo:** Notebook · **Notebook:** [`03_cassandra_pandas.ipynb`](../notebooks/03_cassandra_pandas.ipynb)

Escritura de DataFrames en tablas de Cassandra y lectura de consultas como DataFrames.

### 4.4 Taller 2 — catálogo de Netflix

**Tipo:** Tarea · **Notebook:** [`04_taller2_cassandra_netflix.ipynb`](../notebooks/04_taller2_cassandra_netflix.ipynb)

Shows de un año, de un tipo y año, número de shows por país y tipo, shows por año y país, y conteos de rating por país, por año y por año y país; cada consulta con su tabla diseñada a medida.

## 5. Conclusiones

1. En Cassandra la tabla se diseña a partir de la consulta: una misma información se replica en varias tablas con distintas claves.
2. La clave de partición determina la distribución y el rendimiento; filtrar fuera de ella exige `ALLOW FILTERING` o una nueva tabla.
3. Las credenciales se cargan desde un archivo local (`token.csv`) que nunca debe versionarse.

## 6. Datos

| Conjunto | Fuente |
|---|---|
| netflix_titles | Catálogo público de Netflix, descargado desde el Drive del curso en el taller. |

## 7. Créditos

- **Autor:** Luis Alberto Castillo Sanabria ([@LCastillo9806](https://github.com/LCastillo9806)).
- **Programa:** Diplomado en Machine Learning y Data Science (MLDS) — Universidad Nacional de Colombia, cohorte 2023.
- Los enunciados, plantillas y textos guía de los talleres son material del equipo docente del diplomado; los créditos originales se conservan al final de cada notebook. Las soluciones, análisis y conclusiones son del autor.
