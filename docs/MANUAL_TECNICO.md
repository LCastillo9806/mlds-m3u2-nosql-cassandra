# Manual técnico — Bases de datos NoSQL columnares con Apache Cassandra (DataStax Astra)

Repositorio: https://github.com/LCastillo9806/mlds-m3u2-nosql-cassandra · Módulo 3 · Introducción a Big Data y bases de datos relacionales · Unidad 2 · Bases de datos NoSQL columnares

## 1. Propósito

Este manual explica cómo instalar el entorno, obtener los datos y ejecutar los notebooks del repositorio, y documenta su estructura técnica y los problemas conocidos.

## 2. Estructura del repositorio

```text
mlds-m3u2-nosql-cassandra/
├── README.md
├── requirements.txt
├── notebooks/
│   ├── 01_conceptos_cassandra.ipynb
│   ├── 02_cassandra_python.ipynb
│   ├── 03_cassandra_pandas.ipynb
│   ├── 04_taller2_cassandra_netflix.ipynb
├── figuras/            # figuras extraídas de las salidas y diagramas
└── docs/
    ├── INFORME.md / INFORME.pdf
    └── MANUAL_TECNICO.md / MANUAL_TECNICO.pdf
```

## 3. Requisitos

- Python 3.10 o superior (los notebooks se ejecutaron originalmente en Google Colab con Python 3.10).
- Navegador web y cuenta de Google para ejecutar en Colab, o Jupyter Lab en local.

| Paquete | Uso |
|---|---|
| `cassandra-driver` | driver de Apache Cassandra / Astra |
| `pandas` | manipulación de datos tabulares |
| `numpy` | cómputo numérico con arreglos |
| `jupyter` | entorno de notebooks |

## 4. Ejecución en Google Colab (recomendada)

1. Abre el notebook con el botón *Abrir en Colab* (tabla siguiente).
2. Ejecuta las celdas en orden (`Entorno de ejecución → Ejecutar todas`).
3. Si una celda instala paquetes con `!pip install`, reinicia el entorno cuando Colab lo solicite.
4. Las celdas de envío al calificador del curso (`session`, `rlxcrypt`, UNCode) solo funcionaban con credenciales del curso: puedes omitirlas.

| Notebook | Colab |
|---|---|
| 01_conceptos_cassandra.ipynb | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m3u2-nosql-cassandra/blob/main/notebooks/01_conceptos_cassandra.ipynb) |
| 02_cassandra_python.ipynb | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m3u2-nosql-cassandra/blob/main/notebooks/02_cassandra_python.ipynb) |
| 03_cassandra_pandas.ipynb | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m3u2-nosql-cassandra/blob/main/notebooks/03_cassandra_pandas.ipynb) |
| 04_taller2_cassandra_netflix.ipynb | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m3u2-nosql-cassandra/blob/main/notebooks/04_taller2_cassandra_netflix.ipynb) |

## 5. Ejecución local

```bash
git clone https://github.com/LCastillo9806/mlds-m3u2-nosql-cassandra.git
cd mlds-m3u2-nosql-cassandra
python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Las celdas propias de Colab (`google.colab.drive.mount`, `files.upload`) deben reemplazarse por rutas locales al ejecutar fuera de Colab.

## 6. Datos

| Conjunto | Fuente |
|---|---|
| netflix_titles | Catálogo público de Netflix, descargado desde el Drive del curso en el taller. |

Los datos no se versionan en el repositorio: se descargan desde las celdas de cada notebook o deben ubicarse junto a él.

## 7. Credenciales y configuración

Los notebooks leen las credenciales de DataStax Astra desde un archivo `token.csv` (columnas `Client Id` y `Client Secret`) y el *secure connect bundle* de tu base. Ninguno de estos archivos se incluye en el repositorio (están en `.gitignore`).

Nunca escribas contraseñas, tokens o cadenas de conexión directamente en un notebook que vayas a publicar.

## 8. Descripción técnica de los notebooks

### `01_conceptos_cassandra.ipynb`

Conceptos de Cassandra — *Query First Design*, creación, consulta, actualización y borrado de datos con CQL.

| Elemento | Valor |
|---|---|
| Celdas de código | 40 |
| Celdas de texto | 33 |
| Celdas ejecutadas | 0 |
| Figuras en las salidas | 0 |
| Librerías importadas | `cassandra`, `google`, `pandas` |
| Funciones definidas | — |

### `02_cassandra_python.ipynb`

Cassandra y Python — Qué es Cassandra, creación de la base de datos, conexión desde Python y ejecución de consultas.

| Elemento | Valor |
|---|---|
| Celdas de código | 5 |
| Celdas de texto | 13 |
| Celdas ejecutadas | 2 |
| Figuras en las salidas | 0 |
| Librerías importadas | `cassandra`, `pandas` |
| Funciones definidas | — |

### `03_cassandra_pandas.ipynb`

Cassandra y Pandas — Escritura de DataFrames en tablas de Cassandra y lectura de consultas como DataFrames.

| Elemento | Valor |
|---|---|
| Celdas de código | 13 |
| Celdas de texto | 11 |
| Celdas ejecutadas | 0 |
| Figuras en las salidas | 0 |
| Librerías importadas | `cassandra`, `numpy`, `pandas` |
| Funciones definidas | — |

### `04_taller2_cassandra_netflix.ipynb`

Taller 2 — catálogo de Netflix — Shows de un año, de un tipo y año, número de shows por país y tipo, shows por año y país, y conteos de rating por país, por año y por año y país; cada consulta con su tabla diseñada a medida.

| Elemento | Valor |
|---|---|
| Celdas de código | 34 |
| Celdas de texto | 60 |
| Celdas ejecutadas | 0 |
| Figuras en las salidas | 0 |
| Librerías importadas | `IPython`, `cassandra`, `pandas`, `rlxcrypt`, `session` |
| Funciones definidas | `shows_year`, `shows_year_type`, `number_shows_country_type`, `shows_year_country`, `number_shows_rating_country`, `number_shows_rating_year`, `number_shows_rating_year_country` |

## 9. Problemas conocidos y solución

Celdas que quedaron con error en la ejecución guardada (se conservan tal cual para reflejar el trabajo original):

| Notebook | Celda | Error | Detalle |
|---|---|---|---|
| 01_conceptos_cassandra.ipynb | 6 | `FileNotFoundError` | ignored |

- Requiere credenciales propias de Astra (`token.csv`); sin ellas la conexión falla.
- `ModuleNotFoundError`: instala el paquete indicado con `pip install <paquete>` o revisa `requirements.txt`.
- `FileNotFoundError`: ejecuta primero la celda de descarga de datos o ajusta la ruta del archivo.
- Versiones: los notebooks se escribieron en 2023; si una API cambió (p. ej. parámetros obsoletos de scikit-learn o pandas), consulta el aviso `FutureWarning` y ajusta el argumento.
