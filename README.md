# Análisis de E-Commerce Brasileño – Dataset Olist (ES / EN)

---

### [Español](#Español)
- [Descripción del Proyecto](#descripción-del-proyecto)
- [Exploración y Limpieza de Datos (Jupyter Notebook)](#exploración-y-limpieza-de-datos-jupyter-notebook)
- [Modelo de Datos y Arquitectura](#modelo-de-datos-y-arquitectura)
- [Dashboards en Power BI](#dashboards-en-power-bi)
  - [Dashboard de Ventas – Overview (2016–2018)](#1-dashboard-de-ventas--overview-20162018)
  - [Freight % of Sales by Product Category](#2-freight--of-sales-by-product-category)
- [Principales Aprendizajes](#principales-aprendizajes)
- [Herramientas Utilizadas](#herramientas-utilizadas)

### [English](#English)
- [Project Overview](#project-overview)
- [Data Exploration & Cleaning (Jupyter Notebook)](#data-exploration--cleaning-jupyter-notebook)
- [Data Model & Architecture](#data-model--architecture)
- [Power BI Dashboards](#power-bi-dashboards)
  - [Sales Overview Dashboard (2016–2018)](#1-sales-overview-dashboard-20162018)
  - [Freight % of Sales by Product Category](#2-freight--of-sales-by-product-category-1)
- [Key Learnings](#key-learnings)
- [Tools & Technologies](#tools--technologies)

---

## Español

### Descripción del Proyecto
Este proyecto presenta un flujo completo de análisis de datos y business intelligence utilizando el dataset público de e-commerce brasileño de Olist. El objetivo principal es analizar el desempeño de ventas de productos y evaluar el impacto de los costos de envío sobre las ventas.

El proyecto cubre todo el proceso analítico: limpieza y validación de datos en Python, almacenamiento y consultas en MySQL, y construcción de dashboards dashboards en Power BI utilizando un modelo multidimensional tipo estrella.

---

### Exploración y Limpieza de Datos (Jupyter Notebook)
**Notebook:** `Brazilian_Ecommerce.ipynb`

El Jupyter Notebook fue utilizado para la exploración inicial, validación y preparación de los datos antes de su visualización.

**Principales tareas realizadas:**
- Conexión a una base de datos MySQL Workbench desde Python.
- Análisis exploratorio y generación de estadísticas descriptivas.
- Revisión de calidad de datos, incluyendo:
  - Identificación de valores nulos y strings vacíos.
  - Detección de registros duplicados.
  - Validación de integridad referencial entre tablas (orders, order_items, products, customers, payments).
- Estandarización de valores categóricos y manejo de datos faltantes (por ejemplo, conversión de strings vacíos a NULL cuando fue necesario).
- Verificación del grano de las tabla* (por ejemplo, confirmando que cada fila en `order_items` representa un producto vendido).
- Preparación de tablas limpias y consistentes para ser consumidas directamente por Power BI.

Este proceso aseguró que el modelo de datos utilizado para visualización fuera confiable, consistente y analíticamente correcto.

---

### Modelo de Datos y Arquitectura
Una vez preparados los datos, Power BI se conectó directamente a la base de datos MySQL, manteniendo una única fuente.

Se diseñó un modelo multidimensional tipo estrella, compuesto por:
- **Tabla de hechos:** ventas a nivel de producto (`order_items`)
- **Tablas de dimensiones:** productos, clientes, órdenes (fechas y estado) y pagos

Este enfoque evita duplicaciones de métricas, mejora el rendimiento y sigue buenas prácticas de Business Intelligence.

---

### Dashboards en Power BI

#### 1️. Dashboard de Ventas – Overview (2016–2018)
Este dashboard ofrece una visión general del desempeño de ventas a lo largo del tiempo.

**Principales visualizaciones y métricas:**
- **KPIs**:
  - Ventas totales
  - Costo total de envío
  - Total de órdenes
  - Total de productos vendidos
- **Ventas por categoría de producto** para identificar las categorías con mayor contribución.
- **Evolución de ventas por año y mes** para analizar crecimiento y estacionalidad.
- Filtros interactivos por fecha, estado y ciudad.

**Pregunta de negocio principal:**
> ¿Cómo evolucionan las ventas y qué categorías generan mayor ingreso?

---

#### 2️. Freight % of Sales by Product Category
Este dashboard se enfoca en el impacto logístico de los costos de envío.

**Análisis principal:**
- Comparación entre ventas totales y costo total de envío.
- Costo promedio de envío.
- Freight % of Sales (porcentaje del costo de envío sobre las ventas).
- Relación entre peso promedio del producto y costo de envío por categoría.
- Identificación de categorías donde el envío representa una mayor proporción del ingreso, lo que puede afectar la rentabilidad.

**Pregunta de negocio principal:**
> ¿Qué categorías de productos son más costosas de enviar en relación con su valor de venta?

---

### Principales Aprendizajes
- Los costos de envío pueden tener un impacto significativo en la rentabilidad según las características del producto (peso y dimensiones).
- Un alto volumen de ventas no siempre implica una logística eficiente.
- Un correcto modelado de datos es clave para evitar errores de agregación y obtener métricas confiables.

---

### Herramientas Utilizadas
- **Python** (análisis, validación y estadísticas)
- **MySQL / MySQL Workbench**
- **Power BI**
- **Jupyter Notebook**

---

## English

### Project Overview
This project presents an end-to-end data analytics and business intelligence workflow using the Brazilian e-commerce public dataset (Olist). The main goal is to analyze product sales performance and evaluate the impact of freight costs on sales.

The project covers the full analytics pipeline: data cleaning and validation in Python, data storage and querying in MySQL, and dashboard development in Power BI using a star schema model.

---

### Data Exploration & Cleaning (Jupyter Notebook)
**Notebook:** `Brazilian_Ecommerce.ipynb`

The Jupyter Notebook was used for data exploration, validation, and preparation prior to visualization.

**Key tasks performed:**
- Connected to a MySQL database using Python.
- Performed exploratory analysis and descriptive statistics.
- Executed data quality checks, including:
  - Missing values and empty strings detection.
  - Duplicate records identification.
  - Referential integrity validation across tables (orders, order_items, products, customers, payments).
- Standardized categorical fields and handled missing data (e.g., converting empty strings to NULL when required).
- Verified table grain (e.g., confirming that each row in `order_items` represents one product sold).
- Prepared clean and consistent tables to be consumed directly by Power BI.

This step ensured the analytical model was reliable, consistent, and accurate

---

### Data Model & Architecture
After data preparation, Power BI was connected directly to the MySQL database, ensuring a single source of truth.

A multidimensional star schema was implemented, including:
- **Fact table:** product-level sales (`order_items`)
- **Dimension tables:** products, customers, orders (time and status), and payments

This approach avoids metric duplication, improves performance, and follows BI best practices.

---

### Power BI Dashboards

#### 1️. Sales Overview Dashboard (2016–2018)
This dashboard provides a high-level view of sales performance over time.

**Key visuals and metrics:**
- **KPIs**:
  - Total Sales
  - Total Freight Cost
  - Total Orders
  - Total Items Sold
- **Sales by Product Category** to identify top-performing categories.
- **Sales trend by year and month** to analyze growth and seasonality.
- Interactive filters by date, state, and city.

**Main business question:**
> How do sales evolve over time and which categories drive revenue?

---

#### 2️. Freight % of Sales by Product Category
This dashboard focuses on **logistics efficiency and freight cost impact**.

**Key analysis:**
- Total Sales vs Total Freight Cost comparison.
- Average Freight Cost.
- Freight % of Sales (freight cost as a percentage of sales).
- Relationship between average product weight and freight cost by category.
- Identification of categories where freight represents a high share of revenue, potentially impacting profitability.

**Main business question:**
> Which product categories are more expensive to ship relative to their sales value?

---

### Key Learnings
- Freight costs can significantly impact profitability depending on product characteristics (weight and dimensions).
- High sales volume does not always imply efficient logistics.
- Proper data modeling is essential to avoid incorrect aggregations and ensure trustworthy KPIs.

---

### Tools & Technologies
- **Python** (analysis, validation, statistics)
- **MySQL / MySQL Workbench**
- **Power BI**
- **Jupyter Notebook**
