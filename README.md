# SQL Select Fundamentals — TechStore

Práctica del curso de Data Analytics (Coderhouse). Tres consultas `SELECT` sobre la tabla `sales` de **TechStore** (caso ficticio) para responder pedidos del equipo de finanzas, y hacer que los datos sean legibles para quienes toman decisiones.

## 📂 Estructura

    sql-select-fundamentals/
    ├── consultas_basicas.sql   # Creación de la tabla, carga de datos y 3 consultas
    └── README.md

## 🔍 Las consultas

| # | Pedido de finanzas | Qué hace |
|---|---|---|
| 1 | Entender la tabla | `SELECT *`: muestra todas las columnas para explorar la estructura |
| 2 | Cliente, producto y monto | Selecciona solo `customer_id`, `product_id` y `total_amount` |
| 3 | Nombres comprensibles | Renombra columnas con `AS`: `fecha_pedido`, `nombre_producto`, `cantidad_unidades` |

## ❓ ¿Por qué es mala práctica usar `SELECT *` en producción?

`SELECT *` es útil para **explorar** una tabla nueva, pero en un reporte o sistema en uso trae problemas:

1. **Rendimiento:** trae todas las columnas aunque solo se necesiten tres. En una tabla de millones de filas, eso significa más datos transferidos, más memoria y consultas más lentas.
2. **Mantenibilidad:** si mañana alguien agrega, quita o reordena columnas en `sales`, un `SELECT *` cambia su resultado sin aviso, y un reporte o dashboard que dependía del orden de las columnas puede romperse. Nombrar las columnas hace explícito qué necesita cada consulta.
3. **Seguridad:** si la tabla incorpora datos sensibles (como el email o el documento de un cliente), `SELECT *` los expone a cualquiera que reciba el resultado. Elegir columnas aplica el principio de **mínimo acceso**: cada área ve solo lo que necesita.

## 🏷️ ¿Por qué son importantes los alias para un stakeholder no técnico?

Los nombres técnicos están pensados para la base de datos, no para las personas. Un alias traduce la columna al **lenguaje del negocio** y reduce errores de interpretación.

**Ejemplo:**

    SELECT total_amount AS monto_total_venta
    FROM sales;

Para alguien de finanzas, `total_amount` deja dudas: ¿en qué moneda está?, ¿incluye impuestos?, ¿es por unidad o por pedido? Con un alias claro, la persona entiende el dato sin conocer la base. Si además se conoce el detalle, el alias puede decirlo, por ejemplo `monto_total_venta_con_igv`.

Esto evita errores reales: si no queda claro que el monto **ya incluye** impuestos, alguien podría volver a sumárselos y presentar una cifra inflada.

**Regla:** los alias van en **snake_case** y sin espacios (`monto_total`, no `Monto Total`), porque SQL interpretaría la segunda palabra como un elemento aparte.

## ▶️ Cómo ejecutarlo
Abrir `consultas_basicas.sql` en SSMS (SQL Server Express) y ejecutarlo completo: crea la tabla `sales`, carga 10 registros de ejemplo y corre las tres consultas.

## 🛠️ Herramientas
SQL Server Express · SSMS · T-SQL (`SELECT`, `AS`)
