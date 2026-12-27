# Team Challenge SQL - IberTech

**Autor:** Isaac Cuesta  
**Bootcamp:** AI Engineering - The Bridge

## 1. Descripción del proyecto

Este proyecto tiene como objetivo aplicar los conocimientos
adquiridos durante el módulo de SQL y bases de datos del Bootcamp
de AI Engineering.

El trabajo se divide en dos partes. La primera consiste en
resolver un caso de investigación mediante consultas SQL y la
segunda en diseñar e implementar una base de datos relacional
para una empresa ficticia de comercio electrónico.

## 2. Parte I - SQL Murder Mystery

Resolución de un asesinato ficticio ocurrido en SQL City mediante
el análisis de una base de datos SQLite.

Durante la investigación se han utilizado consultas SQL con
operaciones de filtrado, ordenación, agrupación, funciones de
agregación y combinación de tablas mediante JOIN.

[Acceder al notebook de investigación](parte_1_sql_murder_mystery/investigacion.ipynb)

## 3. Parte II - IberTech

IberTech es una empresa ficticia dedicada a la comercialización
de productos tecnológicos en diferentes países europeos.

El objetivo es centralizar la información de la empresa mediante
una base de datos que permita gestionar su actividad comercial
y realizar análisis de negocio.

### 3.1. Modelo entidad-relación

![Diagrama ER](parte_2_modelo_bigquery/docs/er_diagram.png)

El modelo está compuesto por siete tablas y se ha diseñado
siguiendo los principios de normalización hasta la tercera
forma normal (3NF).

[Consultar justificación de la normalización](parte_2_modelo_bigquery/docs/normalizacion.md)

### 3.2. Datos generados

Los datos se han generado de forma sintética mediante Python
y la librería Faker.

| Tabla | Número de registros |
|---|---:|
| customers | 500 |
| categories | 7 |
| products | 70 |
| orders | 2.000 |
| order_items | 4.500 |
| payments | 2.000 |
| reviews | 1.105 |
| **Total** | **10.182** |

### 3.3. Consultas analíticas

Se han realizado seis consultas para analizar diferentes
aspectos del negocio:

- Evolución mensual de los ingresos.
- Productos más vendidos.
- Distribución geográfica de los clientes.
- Rentabilidad por categoría.
- Tiempo medio de entrega.
- Satisfacción de los clientes.

## 4. Tecnologías utilizadas

- Python
- SQL
- SQLite
- Google BigQuery
- Google Cloud
- Pandas
- Faker
- Jupyter Notebook
- dbdiagram.io
- Git y GitHub

## 5. Instrucciones de ejecución

1. Clonar el repositorio.
2. Crear y activar un entorno virtual de Python.
3. Instalar las dependencias incluidas en requirements.txt.
4. Crear un proyecto en Google Cloud con acceso a BigQuery.
5. Configurar las credenciales de la cuenta de servicio.
6. Crear el archivo .env tomando como referencia .env.example.
7. Ejecutar los notebooks siguiendo el orden indicado.

Los notebooks deben ejecutarse desde sus respectivas carpetas.

## 6. Orden de ejecución de los notebooks

| Notebook | Función |
|---|---|
| [01_setup_bigquery](parte_2_modelo_bigquery/notebooks/01_setup_bigquery.ipynb) | Creación del dataset y las tablas |
| [02_generate_data](parte_2_modelo_bigquery/notebooks/02_generate_data.ipynb) | Generación, validación y carga de datos |
| [03_queries_verification](parte_2_modelo_bigquery/notebooks/03_queries_verification.ipynb) | Consultas analíticas e interpretación de resultados |

## 7. Seguridad

Las credenciales de Google Cloud, el archivo .env y el entorno
virtual se encuentran excluidos del repositorio mediante
el archivo .gitignore.# Team Challenge SQL - IberTech

**Autor:** Isaac Cuesta  
**Bootcamp:** AI Engineering - The Bridge

## 1. Descripción del proyecto

Este proyecto tiene como objetivo aplicar los conocimientos adquiridos durante el módulo de SQL y bases de datos del Bootcamp de AI Engineering.

El trabajo se divide en dos partes. La primera consiste en resolver un caso de investigación mediante consultas SQL y la segunda en diseñar e implementar una base de datos relacional para una empresa ficticia de comercio electrónico.

## 2. Parte I - SQL Murder Mystery

Resolución de un asesinato ficticio ocurrido en SQL City mediante el análisis de una base de datos SQLite.

Durante la investigación se han utilizado consultas SQL con operaciones de filtrado, ordenación, agrupación, funciones de agregación y combinación de tablas mediante JOIN.

[Acceder al notebook de investigación](parte_1_sql_murder_mystery/investigacion.ipynb)

## 3. Parte II - IberTech

IberTech es una empresa ficticia dedicada a la comercialización de productos tecnológicos en diferentes países europeos.

El objetivo es centralizar la información de la empresa mediante una base de datos que permita gestionar su actividad comercial y realizar análisis de negocio.

### 3.1. Modelo entidad-relación

![Diagrama ER](parte_2_modelo_bigquery/docs/er_diagram.png)

El modelo está compuesto por siete tablas y se ha diseñado siguiendo los principios de normalización hasta la tercera # Team Challenge SQL - IberTech

**Autor:** Isaac Cuesta  
**Bootcamp:** AI Engineering - The Bridge

## 1. Descripción del proyecto

Este proyecto tiene como objetivo aplicar los conocimientos
adquiridos durante el módulo de SQL y bases de datos del Bootcamp
de AI Engineering.

El trabajo se divide en dos partes. La primera consiste en
resolver un caso de investigación mediante consultas SQL y la
segunda en diseñar e implementar una base de datos relacional
para una empresa ficticia de comercio electrónico.

## 2. Parte I - SQL Murder Mystery

Resolución de un asesinato ficticio ocurrido en SQL City mediante
el análisis de una base de datos SQLite.

Durante la investigación se han utilizado consultas SQL con
operaciones de filtrado, ordenación, agrupación, funciones de
agregación y combinación de tablas mediante JOIN.

[Acceder al notebook de investigación](parte_1_sql_murder_mystery/investigacion.ipynb)

## 3. Parte II - IberTech

IberTech es una empresa ficticia dedicada a la comercialización
de productos tecnológicos en diferentes países europeos.

El objetivo es centralizar la información de la empresa mediante
una base de datos que permita gestionar su actividad comercial
y realizar análisis de negocio.

### 3.1. Modelo entidad-relación

![Diagrama ER](parte_2_modelo_bigquery/docs/er_diagram.png)

El modelo está compuesto por siete tablas y se ha diseñado
siguiendo los principios de normalización hasta la tercera
forma normal (3NF).

[Consultar justificación de la normalización](parte_2_modelo_bigquery/docs/normalizacion.md)

### 3.2. Datos generados

Los datos se han generado de forma sintética mediante Python
y la librería Faker.

| Tabla | Número de registros |
|---|---:|
| customers | 500 |
| categories | 7 |
| products | 70 |
| orders | 2.000 |
| order_items | 4.500 |
| payments | 2.000 |
| reviews | 1.105 |
| **Total** | **10.182** |

### 3.3. Consultas analíticas

Se han realizado seis consultas para analizar diferentes
aspectos del negocio:

- Evolución mensual de los ingresos.
- Productos más vendidos.
- Distribución geográfica de los clientes.
- Rentabilidad por categoría.
- Tiempo medio de entrega.
- Satisfacción de los clientes.

## 4. Tecnologías utilizadas

- Python
- SQL
- SQLite
- Google BigQuery
- Google Cloud
- Pandas
- Faker
- Jupyter Notebook
- dbdiagram.io
- Git y GitHub

## 5. Instrucciones de ejecución

1. Clonar el repositorio.
2. Crear y activar un entorno virtual de Python.
3. Instalar las dependencias incluidas en requirements.txt.
4. Crear un proyecto en Google Cloud con acceso a BigQuery.
5. Configurar las credenciales de la cuenta de servicio.
6. Crear el archivo .env tomando como referencia .env.example.
7. Ejecutar los notebooks siguiendo el orden indicado.

Los notebooks deben ejecutarse desde sus respectivas carpetas.

## 6. Orden de ejecución de los notebooks

| Notebook | Función |
|---|---|
| [01_setup_bigquery](parte_2_modelo_bigquery/notebooks/01_setup_bigquery.ipynb) | Creación del dataset y las tablas |
| [02_generate_data](parte_2_modelo_bigquery/notebooks/02_generate_data.ipynb) | Generación, validación y carga de datos |
| [03_queries_verification](parte_2_modelo_bigquery/notebooks/03_queries_verification.ipynb) | Consultas analíticas e interpretación de resultados |

## 7. Seguridad

Las credenciales de Google Cloud, el archivo .env y el entorno
virtual se encuentran excluidos del repositorio mediante
el archivo .gitignore.# Team Challenge SQL - IberTech

**Autor:** Isaac Cuesta  
**Bootcamp:** AI Engineering - The Bridge

## 1. Descripción del proyecto

Este proyecto tiene como objetivo aplicar los conocimientos
adquiridos durante el módulo de SQL y bases de datos del Bootcamp
de AI Engineering.

El trabajo se divide en dos partes. La primera consiste en
resolver un caso de investigación mediante consultas SQL y la
segunda en diseñar e implementar una base de datos relacional
para una empresa ficticia de comercio electrónico.

## 2. Parte I - SQL Murder Mystery

Resolución de un asesinato ficticio ocurrido en SQL City mediante
el análisis de una base de datos SQLite.

Durante la investigación se han utilizado consultas SQL con
operaciones de filtrado, ordenación, agrupación, funciones de
agregación y combinación de tablas mediante JOIN.

[Acceder al notebook de investigación](parte_1_sql_murder_mystery/investigacion.ipynb)

## 3. Parte II - IberTech

IberTech es una empresa ficticia dedicada a la comercialización
de productos tecnológicos en diferentes países europeos.

El objetivo es centralizar la información de la empresa mediante
una base de datos que permita gestionar su actividad comercial
y realizar análisis de negocio.

### 3.1. Modelo entidad-relación

![Diagrama ER](parte_2_modelo_bigquery/docs/er_diagram.png)

El modelo está compuesto por siete tablas y se ha diseñado
siguiendo los principios de normalización hasta la tercera
forma normal (3NF).

[Consultar justificación de la normalización](parte_2_modelo_bigquery/docs/normalizacion.md)

### 3.2. Datos generados

Los datos se han generado de forma sintética mediante Python
y la librería Faker.

| Tabla | Número de registros |
|---|---:|
| customers | 500 |
| categories | 7 |
| products | 70 |
| orders | 2.000 |
| order_items | 4.500 |
| payments | 2.000 |
| reviews | 1.105 |
| **Total** | **10.182** |

### 3.3. Consultas analíticas

Se han realizado seis consultas para analizar diferentes
aspectos del negocio:

- Evolución mensual de los ingresos.
- Productos más vendidos.
- Distribución geográfica de los clientes.
- Rentabilidad por categoría.
- Tiempo medio de entrega.
- Satisfacción de los clientes.

## 4. Tecnologías utilizadas

- Python
- SQL
- SQLite
- Google BigQuery
- Google Cloud
- Pandas
- Faker
- Jupyter Notebook
- dbdiagram.io
- Git y GitHub

## 5. Instrucciones de ejecución

1. Clonar el repositorio.
2. Crear y activar un entorno virtual de Python.
3. Instalar las dependencias incluidas en requirements.txt.
4. Crear un proyecto en Google Cloud con acceso a BigQuery.
5. Configurar las credenciales de la cuenta de servicio.
6. Crear el archivo .env tomando como referencia .env.example.
7. Ejecutar los notebooks siguiendo el orden indicado.

Los notebooks deben ejecutarse desde sus respectivas carpetas.

## 6. Orden de ejecución de los notebooks

| Notebook | Función |
|---|---|
| [01_setup_bigquery](parte_2_modelo_bigquery/notebooks/01_setup_bigquery.ipynb) | Creación del dataset y las tablas |
| [02_generate_data](parte_2_modelo_bigquery/notebooks/02_generate_data.ipynb) | Generación, validación y carga de datos |
| [03_queries_verification](parte_2_modelo_bigquery/notebooks/03_queries_verification.ipynb) | Consultas analíticas e interpretación de resultados |

## 7. Seguridad

Las credenciales de Google Cloud, el archivo .env y el entorno
virtual se encuentran excluidos del repositorio mediante
el archivo .gitignore.# Team Challenge SQL - IberTech

**Autor:** Isaac Cuesta  
**Bootcamp:** AI Engineering - The Bridge

## 1. Descripción del proyecto

Este proyecto tiene como objetivo aplicar los conocimientos
adquiridos durante el módulo de SQL y bases de datos del Bootcamp
de AI Engineering.

El trabajo se divide en dos partes. La primera consiste en
resolver un caso de investigación mediante consultas SQL y la
segunda en diseñar e implementar una base de datos relacional
para una empresa ficticia de comercio electrónico.

## 2. Parte I - SQL Murder Mystery

Resolución de un asesinato ficticio ocurrido en SQL City mediante
el análisis de una base de datos SQLite.

Durante la investigación se han utilizado consultas SQL con
operaciones de filtrado, ordenación, agrupación, funciones de
agregación y combinación de tablas mediante JOIN.

[Acceder al notebook de investigación](parte_1_sql_murder_mystery/investigacion.ipynb)

## 3. Parte II - IberTech

IberTech es una empresa ficticia dedicada a la comercialización
de productos tecnológicos en diferentes países europeos.

El objetivo es centralizar la información de la empresa mediante
una base de datos que permita gestionar su actividad comercial
y realizar análisis de negocio.

### 3.1. Modelo entidad-relación

![Diagrama ER](parte_2_modelo_bigquery/docs/er_diagram.png)

El modelo está compuesto por siete tablas y se ha diseñado
siguiendo los principios de normalización hasta la tercera
forma normal (3NF).

[Consultar justificación de la normalización](parte_2_modelo_bigquery/docs/normalizacion.md)

### 3.2. Datos generados

Los datos se han generado de forma sintética mediante Python
y la librería Faker.

| Tabla | Número de registros |
|---|---:|
| customers | 500 |
| categories | 7 |
| products | 70 |
| orders | 2.000 |
| order_items | 4.500 |
| payments | 2.000 |
| reviews | 1.105 |
| **Total** | **10.182** |

### 3.3. Consultas analíticas

Se han realizado seis consultas para analizar diferentes
aspectos del negocio:

- Evolución mensual de los ingresos.
- Productos más vendidos.
- Distribución geográfica de los clientes.
- Rentabilidad por categoría.
- Tiempo medio de entrega.
- Satisfacción de los clientes.

## 4. Tecnologías utilizadas

- Python
- SQL
- SQLite
- Google BigQuery
- Google Cloud
- Pandas
- Faker
- Jupyter Notebook
- dbdiagram.io
- Git y GitHub

## 5. Instrucciones de ejecución

1. Clonar el repositorio.
2. Crear y activar un entorno virtual de Python.
3. Instalar las dependencias incluidas en requirements.txt.
4. Crear un proyecto en Google Cloud con acceso a BigQuery.
5. Configurar las credenciales de la cuenta de servicio.
6. Crear el archivo .env tomando como referencia .env.example.
7. Ejecutar los notebooks siguiendo el orden indicado.

Los notebooks deben ejecutarse desde sus respectivas carpetas.

## 6. Orden de ejecución de los notebooks

| Notebook | Función |
|---|---|
| [01_setup_bigquery](parte_2_modelo_bigquery/notebooks/01_setup_bigquery.ipynb) | Creación del dataset y las tablas |
| [02_generate_data](parte_2_modelo_bigquery/notebooks/02_generate_data.ipynb) | Generación, validación y carga de datos |
| [03_queries_verification](parte_2_modelo_bigquery/notebooks/03_queries_verification.ipynb) | Consultas analíticas e interpretación de resultados |

## 7. Seguridad

Las credenciales de Google Cloud, el archivo .env y el entorno
virtual se encuentran excluidos del repositorio mediante
el archivo .gitignore.# Team Challenge SQL - IberTech

**Autor:** Isaac Cuesta  
**Bootcamp:** AI Engineering - The Bridge

## 1. Descripción del proyecto

Este proyecto tiene como objetivo aplicar los conocimientos
adquiridos durante el módulo de SQL y bases de datos del Bootcamp
de AI Engineering.

El trabajo se divide en dos partes. La primera consiste en
resolver un caso de investigación mediante consultas SQL y la
segunda en diseñar e implementar una base de datos relacional
para una empresa ficticia de comercio electrónico.

## 2. Parte I - SQL Murder Mystery

Resolución de un asesinato ficticio ocurrido en SQL City mediante
el análisis de una base de datos SQLite.

Durante la investigación se han utilizado consultas SQL con
operaciones de filtrado, ordenación, agrupación, funciones de
agregación y combinación de tablas mediante JOIN.

[Acceder al notebook de investigación](parte_1_sql_murder_mystery/investigacion.ipynb)

## 3. Parte II - IberTech

IberTech es una empresa ficticia dedicada a la comercialización
de productos tecnológicos en diferentes países europeos.

El objetivo es centralizar la información de la empresa mediante
una base de datos que permita gestionar su actividad comercial
y realizar análisis de negocio.

### 3.1. Modelo entidad-relación

![Diagrama ER](parte_2_modelo_bigquery/docs/er_diagram.png)

El modelo está compuesto por siete tablas y se ha diseñado
siguiendo los principios de normalización hasta la tercera
forma normal (3NF).

[Consultar justificación de la normalización](parte_2_modelo_bigquery/docs/normalizacion.md)

### 3.2. Datos generados

Los datos se han generado de forma sintética mediante Python
y la librería Faker.

| Tabla | Número de registros |
|---|---:|
| customers | 500 |
| categories | 7 |
| products | 70 |
| orders | 2.000 |
| order_items | 4.500 |
| payments | 2.000 |
| reviews | 1.105 |
| **Total** | **10.182** |

### 3.3. Consultas analíticas

Se han realizado seis consultas para analizar diferentes
aspectos del negocio:

- Evolución mensual de los ingresos.
- Productos más vendidos.
- Distribución geográfica de los clientes.
- Rentabilidad por categoría.
- Tiempo medio de entrega.
- Satisfacción de los clientes.

## 4. Tecnologías utilizadas

- Python
- SQL
- SQLite
- Google BigQuery
- Google Cloud
- Pandas
- Faker
- Jupyter Notebook
- dbdiagram.io
- Git y GitHub

## 5. Instrucciones de ejecución

1. Clonar el repositorio.
2. Crear y activar un entorno virtual de Python.
3. Instalar las dependencias incluidas en requirements.txt.
4. Crear un proyecto en Google Cloud con acceso a BigQuery.
5. Configurar las credenciales de la cuenta de servicio.
6. Crear el archivo .env tomando como referencia .env.example.
7. Ejecutar los notebooks siguiendo el orden indicado.

Los notebooks deben ejecutarse desde sus respectivas carpetas.

## 6. Orden de ejecución de los notebooks

| Notebook | Función |
|---|---|
| [01_setup_bigquery](parte_2_modelo_bigquery/notebooks/01_setup_bigquery.ipynb) | Creación del dataset y las tablas |
| [02_generate_data](parte_2_modelo_bigquery/notebooks/02_generate_data.ipynb) | Generación, validación y carga de datos |
| [03_queries_verification](parte_2_modelo_bigquery/notebooks/03_queries_verification.ipynb) | Consultas analíticas e interpretación de resultados |

## 7. Seguridad

Las credenciales de Google Cloud, el archivo .env y el entorno
virtual se encuentran excluidos del repositorio mediante
el archivo .gitignore.# Team Challenge SQL - IberTech

**Autor:** Isaac Cuesta  
**Bootcamp:** AI Engineering - The Bridge

## 1. Descripción del proyecto

Este proyecto tiene como objetivo aplicar los conocimientos
adquiridos durante el módulo de SQL y bases de datos del Bootcamp
de AI Engineering.

El trabajo se divide en dos partes. La primera consiste en
resolver un caso de investigación mediante consultas SQL y la
segunda en diseñar e implementar una base de datos relacional
para una empresa ficticia de comercio electrónico.

## 2. Parte I - SQL Murder Mystery

Resolución de un asesinato ficticio ocurrido en SQL City mediante
el análisis de una base de datos SQLite.

Durante la investigación se han utilizado consultas SQL con
operaciones de filtrado, ordenación, agrupación, funciones de
agregación y combinación de tablas mediante JOIN.

[Acceder al notebook de investigación](parte_1_sql_murder_mystery/investigacion.ipynb)

## 3. Parte II - IberTech

IberTech es una empresa ficticia dedicada a la comercialización
de productos tecnológicos en diferentes países europeos.

El objetivo es centralizar la información de la empresa mediante
una base de datos que permita gestionar su actividad comercial
y realizar análisis de negocio.

### 3.1. Modelo entidad-relación

![Diagrama ER](parte_2_modelo_bigquery/docs/er_diagram.png)

El modelo está compuesto por siete tablas y se ha diseñado
siguiendo los principios de normalización hasta la tercera
forma normal (3NF).

[Consultar justificación de la normalización](parte_2_modelo_bigquery/docs/normalizacion.md)

### 3.2. Datos generados

Los datos se han generado de forma sintética mediante Python
y la librería Faker.

| Tabla | Número de registros |
|---|---:|
| customers | 500 |
| categories | 7 |
| products | 70 |
| orders | 2.000 |
| order_items | 4.500 |
| payments | 2.000 |
| reviews | 1.105 |
| **Total** | **10.182** |

### 3.3. Consultas analíticas

Se han realizado seis consultas para analizar diferentes
aspectos del negocio:

- Evolución mensual de los ingresos.
- Productos más vendidos.
- Distribución geográfica de los clientes.
- Rentabilidad por categoría.
- Tiempo medio de entrega.
- Satisfacción de los clientes.

## 4. Tecnologías utilizadas

- Python
- SQL
- SQLite
- Google BigQuery
- Google Cloud
- Pandas
- Faker
- Jupyter Notebook
- dbdiagram.io
- Git y GitHub

## 5. Instrucciones de ejecución

1. Clonar el repositorio.
2. Crear y activar un entorno virtual de Python.
3. Instalar las dependencias incluidas en requirements.txt.
4. Crear un proyecto en Google Cloud con acceso a BigQuery.
5. Configurar las credenciales de la cuenta de servicio.
6. Crear el archivo .env tomando como referencia .env.example.
7. Ejecutar los notebooks siguiendo el orden indicado.

Los notebooks deben ejecutarse desde sus respectivas carpetas.

## 6. Orden de ejecución de los notebooks

| Notebook | Función |
|---|---|
| [01_setup_bigquery](parte_2_modelo_bigquery/notebooks/01_setup_bigquery.ipynb) | Creación del dataset y las tablas |
| [02_generate_data](parte_2_modelo_bigquery/notebooks/02_generate_data.ipynb) | Generación, validación y carga de datos |
| [03_queries_verification](parte_2_modelo_bigquery/notebooks/03_queries_verification.ipynb) | Consultas analíticas e interpretación de resultados |

## 7. Seguridad

Las credenciales de Google Cloud, el archivo .env y el entorno
virtual se encuentran excluidos del repositorio mediante
el archivo .gitignore.forma normal (3NF).

[Consultar justificación de la normalización](parte_2_modelo_bigquery/docs/normalizacion.md)

### 3.2. Datos generados

Los datos se han generado de forma sintética mediante Python
y la librería Faker.

| Tabla | Número de registros |
|---|---:|
| customers | 500 |
| categories | 7 |
| products | 70 |
| orders | 2.000 |
| order_items | 4.500 |
| payments | 2.000 |
| reviews | 1.105 |
| **Total** | **10.182** |

### 3.3. Consultas analíticas

Se han realizado seis consultas para analizar diferentes
aspectos del negocio:

- Evolución mensual de los ingresos.
- Productos más vendidos.
- Distribución geográfica de los clientes.
- Rentabilidad por categoría.
- Tiempo medio de entrega.
- Satisfacción de los clientes.

## 4. Tecnologías utilizadas

- Python
- SQL
- SQLite
- Google BigQuery
- Google Cloud
- Pandas
- Faker
- Jupyter Notebook
- dbdiagram.io
- Git y GitHub

## 5. Instrucciones de ejecución

1. Clonar el repositorio.
2. Crear y activar un entorno virtual de Python.
3. Instalar las dependencias incluidas en requirements.txt.
4. Crear un proyecto en Google Cloud con acceso a BigQuery.
5. Configurar las credenciales de la cuenta de servicio.
6. Crear el archivo .env tomando como referencia .env.example.
7. Ejecutar los notebooks siguiendo el orden indicado.

Los notebooks deben ejecutarse desde sus respectivas carpetas.

## 6. Orden de ejecución de los notebooks

| Notebook | Función |
|---|---|
| [01_setup_bigquery](parte_2_modelo_bigquery/notebooks/01_setup_bigquery.ipynb) | Creación del dataset y las tablas |
| [02_generate_data](parte_2_modelo_bigquery/notebooks/02_generate_data.ipynb) | Generación, validación y carga de datos |
| [03_queries_verification](parte_2_modelo_bigquery/notebooks/03_queries_verification.ipynb) | Consultas analíticas e interpretación de resultados |

## 7. Seguridad

Las credenciales de Google Cloud, el archivo .env y el entorno
virtual se encuentran excluidos del repositorio mediante
el archivo .gitignore.# Team Challenge SQL - IberTech

**Autor:** Isaac Cuesta  
**Bootcamp:** AI Engineering - The Bridge

## 1. Descripción del proyecto

Este proyecto tiene como objetivo aplicar los conocimientos
adquiridos durante el módulo de SQL y bases de datos del Bootcamp
de AI Engineering.

El trabajo se divide en dos partes. La primera consiste en
resolver un caso de investigación mediante consultas SQL y la
segunda en diseñar e implementar una base de datos relacional
para una empresa ficticia de comercio electrónico.

## 2. Parte I - SQL Murder Mystery

Resolución de un asesinato ficticio ocurrido en SQL City mediante
el análisis de una base de datos SQLite.

Durante la investigación se han utilizado consultas SQL con
operaciones de filtrado, ordenación, agrupación, funciones de
agregación y combinación de tablas mediante JOIN.

[Acceder al notebook de investigación](parte_1_sql_murder_mystery/investigacion.ipynb)

## 3. Parte II - IberTech

IberTech es una empresa ficticia dedicada a la comercialización
de productos tecnológicos en diferentes países europeos.

El objetivo es centralizar la información de la empresa mediante
una base de datos que permita gestionar su actividad comercial
y realizar análisis de negocio.

### 3.1. Modelo entidad-relación

![Diagrama ER](parte_2_modelo_bigquery/docs/er_diagram.png)

El modelo está compuesto por siete tablas y se ha diseñado
siguiendo los principios de normalización hasta la tercera
forma normal (3NF).

[Consultar justificación de la normalización](parte_2_modelo_bigquery/docs/normalizacion.md)

### 3.2. Datos generados

Los datos se han generado de forma sintética mediante Python
y la librería Faker.

| Tabla | Número de registros |
|---|---:|
| customers | 500 |
| categories | 7 |
| products | 70 |
| orders | 2.000 |
| order_items | 4.500 |
| payments | 2.000 |
| reviews | 1.105 |
| **Total** | **10.182** |

### 3.3. Consultas analíticas

Se han realizado seis consultas para analizar diferentes
aspectos del negocio:

- Evolución mensual de los ingresos.
- Productos más vendidos.
- Distribución geográfica de los clientes.
- Rentabilidad por categoría.
- Tiempo medio de entrega.
- Satisfacción de los clientes.

## 4. Tecnologías utilizadas

- Python
- SQL
- SQLite
- Google BigQuery
- Google Cloud
- Pandas
- Faker
- Jupyter Notebook
- dbdiagram.io
- Git y GitHub

## 5. Instrucciones de ejecución

1. Clonar el repositorio.
2. Crear y activar un entorno virtual de Python.
3. Instalar las dependencias incluidas en requirements.txt.
4. Crear un proyecto en Google Cloud con acceso a BigQuery.
5. Configurar las credenciales de la cuenta de servicio.
6. Crear el archivo .env tomando como referencia .env.example.
7. Ejecutar los notebooks siguiendo el orden indicado.

Los notebooks deben ejecutarse desde sus respectivas carpetas.

## 6. Orden de ejecución de los notebooks

| Notebook | Función |
|---|---|
| [01_setup_bigquery](parte_2_modelo_bigquery/notebooks/01_setup_bigquery.ipynb) | Creación del dataset y las tablas |
| [02_generate_data](parte_2_modelo_bigquery/notebooks/02_generate_data.ipynb) | Generación, validación y carga de datos |
| [03_queries_verification](parte_2_modelo_bigquery/notebooks/03_queries_verification.ipynb) | Consultas analíticas e interpretación de resultados |

## 7. Seguridad

Las credenciales de Google Cloud, el archivo .env y el entorno
virtual se encuentran excluidos del repositorio mediante
el archivo .gitignore.