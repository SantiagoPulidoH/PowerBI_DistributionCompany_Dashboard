# Diccionario de datos — Demo Power BI (Distribución LATAM en Australia)

Este diccionario documenta el dataset sintético usado para el dashboard **“Análisis Estratégico 2025”**.

## Tablas y propósito (visión rápida)

- **Sales**: transacciones de venta (base para ingresos, margen, clientes).
- **InventoryMovements**: movimientos de inventario (importaciones, stock inicial, salidas por venta) para stock/capital.
- **Products**: maestro de productos (categoría, costo, precio, proveedor, forecast 3M).
- **Clients**: maestro de clientes (región, términos de pago).
- **Providers**: maestro de proveedores (país, lead time, puntualidad, riesgo, variación de precios).

## Modelo y relaciones recomendadas

| Relación | Cardinalidad sugerida | Para qué se usa |
| --- | --- | --- |
| Sales[client_id] → Clients[client_id] | Many-to-one | Ventas por cliente, términos de pago, región |
| Sales[product_id] → Products[product_id] | Many-to-one | Ventas por producto, margen, categoría |
| InventoryMovements[product_id] → Products[product_id] | Many-to-one | Cálculo de stock y capital inmovilizado |
| Products[provider_id] → Providers[provider_id] | Many-to-one | Riesgo, puntualidad, variación de precios por proveedor |
| Date table[date] → Sales[date] / InventoryMovements[date] | One-to-many | Series de tiempo, YTD, 12M, quarters |


## Reglas de calidad / hallazgos (para mostrar madurez técnica)

- `InventoryMovements[quantity]` tiene **1 valor no numérico** (`'Tu me pu'`). Debe limpiarse o excluirse.
- `InventoryMovements[quantity]` incluye **valores decimales** (float). Si el negocio opera en unidades, redondear/validar.
- `Products[category]` trae categorías inconsistentes (`snacks`, `SNACKS`, `znackz`, `beverages`, `BEVERAGES`, `beveragez`). Normalizar a un catálogo.
- En `Sales`, `client_name` y `product_name` se repiten como texto aunque existe ID. En modelo final, tratar esos textos como atributos derivados (de dimensión) para evitar inconsistencias.

---

## Clients

| Campo | Tipo (Excel) | Únicos | Nulos | Ejemplos |
| --- | --- | --- | --- | --- |
| client_id | object | 40 | 0 | CL001, CL002 |
| client_name | object | 40 | 0 | Panaderia La 8, Tienda Caribe |
| region | object | 40 | 0 | AUS, Preston, AUS, Ipswich |
| preferred_terms | object | 4 | 0 | 30 days, 14 days |

## InventoryMovements

| Campo | Tipo (Excel) | Únicos | Nulos | Ejemplos |
| --- | --- | --- | --- | --- |
| product_id | object | 90 | 0 | P1000, P1000 |
| product_name | object | 90 | 0 | Tostada MarcaX Colombiana 100, Tostada MarcaX Colombiana 100 |
| date | datetime64[ns] | 48 | 0 | 2024-01-01, 2024-01-01 |
| movement_type | object | 3 | 0 | initial_stock, import |
| quantity | object | 758 | 0 | 390, Tu me pu |
| movement_cost | float64 | 86 | 0 | 4.84, 4.84 |
| import_id | object | 1332 | 1799 | IMP5001, IMP5002 |

## Products

| Campo | Tipo (Excel) | Únicos | Nulos | Ejemplos |
| --- | --- | --- | --- | --- |
| product_id | object | 90 | 0 | P1000, P1001 |
| product_name | object | 90 | 0 | Tostada MarcaX Colombiana 100, Snáck MárcáX Argentiná 101 |
| category | object | 7 | 0 | snacks, snacks |
| cost_price | float64 | 85 | 0 | 4.84, 3.95 |
| sale_price | float64 | 88 | 0 | 6.76, 5.52 |
| suggested_margin | float64 | 35 | 0 | 0.34, 0.45 |
| is_new_import | bool | 2 | 0 | False, False |
| avg_monthly_units_sold | int64 | 29 | 0 | 14, 22 |
| stock_value_estimated | float64 | 87 | 0 | 750.9599999999999, 0.0 |
| provider_id | object | 19 | 0 | PR005, PR003 |
| forecast_3m_value | float64 | 90 | 0 | 269.724, 346.104 |

## Sales

| Campo | Tipo (Excel) | Únicos | Nulos | Ejemplos |
| --- | --- | --- | --- | --- |
| invoice_id | object | 3500 | 0 | INV2001, INV2002 |
| date | datetime64[ns] | 723 | 0 | 2024-07-06, 2024-03-05 |
| client_id | object | 40 | 0 | CL012, CL001 |
| client_name | object | 40 | 0 | Bodega Latina, Panaderia La 8 |
| product_id | object | 90 | 0 | P1004, P1009 |
| product_name | object | 90 | 0 | Galleta Sabores Ecuatoriana 104, Chips Sabores Ecuatoriana 109 |
| quantity | int64 | 115 | 0 | 45, 13 |
| price | float64 | 1160 | 0 | 4.8, 8.35 |
| discount_applied | float64 | 3 | 0 | 0.0, 0.05 |
| unit_price_after_discount | float64 | 1217 | 0 | 4.8, 7.93 |
| total_sale | float64 | 3292 | 0 | 216.0, 103.09 |

## Providers

| Campo | Tipo (Excel) | Únicos | Nulos | Ejemplos |
| --- | --- | --- | --- | --- |
| provider_id | object | 20 | 0 | PR001, PR002 |
| provider_name | object | 20 | 0 | Proveedor Andino, Suministros Pacífico |
| country | object | 5 | 0 | Peru, Chile |
| region | object | 1 | 0 | LATAM, LATAM |
| lead_time_days | int64 | 11 | 0 | 18, 22 |
| price_variation_12m | float64 | 9 | 0 | 0.03, 0.05 |
| on_time_rate | float64 | 19 | 0 | 0.92, 0.88 |
| critical_supplier_flag | bool | 2 | 0 | True, False |
| num_products_supplied | int64 | 7 | 0 | 6, 3 |
| avg_monthly_volume | int64 | 17 | 0 | 1200, 800 |
| risk_score | int64 | 5 | 0 | 3, 2 |


