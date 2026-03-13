# 🗄️ Proyecto Integrador: SQL y Análisis de Datos (Módulo 7)
### Diplomado en Fundamentos de Análisis de Datos — SENCE / Talento Digital

## 📝 Descripción
Este proyecto corresponde al **Módulo 7** y se enfoca en la **integración de Python con SQL**. El objetivo principal es demostrar la capacidad de migrar datos desde archivos planos (CSV) hacia una base de datos relacional (**SQLite**) y realizar consultas complejas para la toma de decisiones de negocio.

Se utiliza el dataset de **E-commerce** desarrollado en los módulos anteriores, enriqueciéndolo con una estructura de base de datos multitable.

## 🎯 Objetivos Técnicos
- **Migración de Datos:** Carga de archivos CSV a tablas SQL mediante `Pandas` y `sqlite3`.
- **Consultas SQL Avanzadas:** Implementación de filtros, agregaciones, subconsultas y lógica condicional.
- **Modelamiento Relacional:** Creación de tablas secundarias y ejecución de `INNER JOIN`.
- **Visualización de Datos:** Generación de gráficos basados directamente en resultados de queries SQL.

## 📂 Estructura del Repositorio

| Archivo | Descripción |
| :--- | :--- |
| `Proyecto_Modulo_7.ipynb` | **Notebook principal** con el flujo ETL y las 7 consultas SQL. |
| `ecommerce.db` | Archivo de base de datos generado automáticamente por el script. |
| `dataset_final_ecommerce.csv` | Fuente de datos original. |
| `README.md` | Documentación del proyecto. |

## 🛠️ Tecnologías Utilizadas
- **Python 3.13**
- **SQLite3** (Motor de base de datos relacional embebido)
- **Pandas** (Manipulación de DataFrames y conexión SQL)
- **Seaborn / Matplotlib** (Visualización de resultados)

## 📊 Consultas SQL Implementadas
El proyecto incluye un análisis profundo mediante las siguientes técnicas:

1. **Agregación Básica:** Ventas totales por ciudad (`SUM`, `GROUP BY`).
2. **Filtros con Subconsultas:** Identificación de clientes con gasto superior al promedio global.
3. **Lógica Condicional (`CASE`):** Segmentación de clientes por rango etario directamente en la query.
4. **Filtros de Grupo (`HAVING`):** Detección de ciudades con promedios de venta críticos (> $2,000).
5. **Operaciones Relacionales (`JOIN`):** Unión de la tabla de clientes con una tabla de regiones geográficas para análisis territorial.

## ⚙️ Instrucciones de Ejecución
1. Asegúrate de tener instalado el entorno de Python y las librerías necesarias:
   ```bash

   py -m pip install pandas seaborn matplotlib
2. Abre el archivo Proyecto_Modulo_7.ipynb en VS Code.
3. Ejecuta todas las celdas. El script creará automáticamente el archivo ecommerce.db.
