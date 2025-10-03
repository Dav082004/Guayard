# 📋 Tienda Aurelion - Documentación del Proyecto

---

## 🎯 Tema

**Tienda Aurelion** es un proyecto de e-commerce sencillo que busca centralizar y organizar la información del negocio en una base de datos. 

Actualmente, los datos están distribuidos en distintos archivos Excel (clientes, productos, ventas y detalles de ventas). El objetivo es **unificar esta información** y aprovecharla para análisis y toma de decisiones.

---

## ❗ Problema

En la situación actual, la gestión de datos de Tienda Aurelion se realiza con múltiples archivos Excel:

### 📁 Archivos Actuales:
- **`Clientes.xlsx`**: datos de los clientes
- **`Productos.xlsx`**: lista de productos con sus precios y stock  
- **`Ventas.xlsx`**: registro de las ventas realizadas
- **`Detalle_ventas.xlsx`**: detalle de qué productos se vendieron en cada venta

### ⚠️ Limitaciones Identificadas:
- ❌ Los datos no están integrados y se duplican entre archivos
- ❌ Es difícil relacionar clientes con sus compras
- ❌ No se identifican fácilmente los productos más vendidos o los clientes más frecuentes
- ❌ La gestión manual no es escalable si el negocio crece

---

## ✅ Solución

La propuesta es implementar un **modelo relacional de base de datos** para Tienda Aurelion, donde:

### 🔗 Estructura Relacional:
- Los **clientes** se relacionan directamente con sus **ventas**
- Cada **venta** puede incluir varios **productos**
- Los **productos** se vinculan a través del **detalle de ventas**

---

## 🚀 Beneficios Esperados

Con esta nueva estructura se logrará:

- ✅ **Centralizar** la información del negocio en un solo lugar
- ✅ **Facilitar** consultas rápidas sobre ventas, clientes y productos
- ✅ **Crear** dashboards en Power BI para visualizar indicadores clave
- ✅ **Establecer** una base sólida que permita escalar a un e-commerce más completo
- ✅ **Automatizar** procesos con soporte de Python

---

## 🗃️ Estructura de la Base de Datos

### 📊 Descripción General

La base de datos se organiza en **4 tablas principales**, cada una derivada de un archivo Excel:

| Tabla | Descripción |
|-------|-------------|
| **`Clientes`** | Contiene los datos de los clientes |
| **`Productos`** | Almacena la información de los productos disponibles en la tienda |
| **`Ventas`** | Registra las ventas realizadas a los clientes |
| **`Detalle_ventas`** | Conecta cada venta con los productos comprados, mostrando cantidad y precios |

### 🔗 Relaciones Entre Tablas

- **Un cliente** puede tener **muchas ventas** (1:N)
- **Una venta** puede incluir **muchos productos** (1:N)  
- **Un producto** puede aparecer en **distintas ventas** (N:M)

---

## 📋 Tipos de Datos por Tabla

### 👥 Tabla Clientes
```sql
- id_cliente      → INTEGER (Primary Key)
- nombre          → VARCHAR(50)
- apellido        → VARCHAR(50)
- email           → VARCHAR(100)
- dirección       → VARCHAR(200)
- teléfono        → VARCHAR(20)
```

### 🛍️ Tabla Productos
```sql
- id_producto     → INTEGER (Primary Key)
- nombre_producto → VARCHAR(100)
- precio_unitario → DECIMAL(10,2)
- categoría       → VARCHAR(50)
- stock           → INTEGER
```

### 💰 Tabla Ventas
```sql
- id_venta        → INTEGER (Primary Key)
- id_cliente      → INTEGER (Foreign Key)
- fecha           → DATE
- total           → DECIMAL(10,2)
```

### 📝 Tabla Detalle_ventas
```sql
- id_detalle      → INTEGER (Primary Key)
- id_venta        → INTEGER (Foreign Key)
- id_producto     → INTEGER (Foreign Key)
- cantidad        → INTEGER
- precio_unitario → DECIMAL(10,2)
- importe         → DECIMAL(10,2)
```

---

## 📈 Escala de la Base de Datos

> **Nota**: La base está pensada como **prototipo académico** / e-commerce sencillo, con posibilidad de crecer.

| Tabla | Volumen Estimado | Descripción |
|-------|------------------|-------------|
| **Clientes** | 100 - 500 registros | Base de clientes inicial |
| **Productos** | 50 - 200 productos | Catálogo de productos |
| **Ventas** | 100 - 1,000 registros/mes | Transacciones mensuales |
| **Detalle_ventas** | Miles de registros | Cada venta incluye varios productos |

---

## 🔧 Programa Python - Información y Desarrollo

### 👥 Información del Equipo
- **Número de equipo**: Grupo 13
- **Integrantes**: _[Pendiente completar]_

### 📋 Descripción del Programa

El programa en Python se conectará a la base de datos de Tienda Aurelion para consultar la información de los clientes, productos, ventas y detalle de ventas. 

#### 🎯 Objetivos principales:
- ✅ **Acceder** a los datos centralizados
- ✅ **Permitir** operaciones básicas de consulta (ver clientes, productos disponibles, ventas realizadas)
- ✅ **Preparar** los datos para análisis o exportación a Power BI

### 📊 Tipos de Escala de Medición de Datos

| Tipo de Dato | Escala | Descripción |
|--------------|--------|-------------|
| **Identificadores** | 🏷️ Nominal | IDs únicos (id_cliente, id_producto) |
| **Texto descriptivo** | 🏷️ Nominal | Nombres, categorías, emails |
| **Fechas** | 📅 Intervalo | Fechas de ventas |
| **Cantidades y precios** | 🔢 Razón | Stocks, precios, totales |

---

## 📊 Diagrama de Flujo del Programa

```mermaid
flowchart TD
    A[Inicio] --> B[Conectar a la BD Tienda Aurelion]
    B --> C{Menú principal}
    C -->|1| D[Mostrar lista de clientes]
    C -->|2| E[Mostrar productos disponibles]
    C -->|3| F[Mostrar ventas]
    C -->|4| G[Mostrar detalle de una venta específica]
    C -->|5| H[Exportar datos a CSV/Excel]
    C -->|6| I[Salir]
    D --> C
    E --> C
    F --> C
    G --> C
    H --> C
    I --> J[Cerrar conexión]
    J --> K[Fin]
```
