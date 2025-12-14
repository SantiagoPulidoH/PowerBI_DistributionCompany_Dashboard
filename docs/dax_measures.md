# Medidas DAX — Demo “Análisis Estratégico 2025”

> Nota: los nombres pueden variar en tu PBIX. La intención aquí es documentar la lógica, no casarte con un naming.

## Ventas y rentabilidad

**Ventas netas**
```DAX
Ventas Netas = SUM ( Sales[total_sale] )
```

**Unidades vendidas**
```DAX
Unidades Vendidas = SUM ( Sales[quantity] )
```

**COGS (costo de ventas)**
```DAX
COGS =
SUMX (
    Sales,
    Sales[quantity] * RELATED ( Products[cost_price] )
)
```

**Utilidad bruta**
```DAX
Utilidad Bruta = [Ventas Netas] - [COGS]
```

**Margen %**
```DAX
Margen % = DIVIDE ( [Utilidad Bruta], [Ventas Netas] )
```

## Clientes

**Clientes activos (período filtrado)**
```DAX
Clientes Activos = DISTINCTCOUNT ( Sales[client_id] )
```

**Clientes activos (últimos 6 meses)**
```DAX
Clientes Activos 6M =
VAR MaxDate = MAX ( 'Date table'[date] )
RETURN
CALCULATE (
    DISTINCTCOUNT ( Sales[client_id] ),
    DATESINPERIOD ( 'Date table'[date], MaxDate, -6, MONTH )
)
```

## Inventario (conceptual)

### 1) Limpieza de quantity (Power Query recomendado)
No intentes arreglar el texto “Tu me pu” con DAX. Arréglalo en **Power Query**:
- Reemplazar errores / valores no numéricos por null o 0.
- Convertir a número entero si aplica.

### 2) Stock en unidades (por producto, al corte)
```DAX
Stock Unidades =
CALCULATE (
    SUM ( InventoryMovements[quantity] ),
    FILTER ( ALL ( 'Date table'[date] ), 'Date table'[date] <= MAX ( 'Date table'[date] ) )
)
```

### 3) Capital inmovilizado (valor inventario)
```DAX
Capital Inmovilizado =
SUMX (
    VALUES ( Products[product_id] ),
    [Stock Unidades] * RELATED ( Products[cost_price] )
)
```

### 4) Días sin venta (por SKU)
```DAX
Dias Sin Venta =
VAR LastSale =
    CALCULATE ( MAX ( Sales[date] ), ALLEXCEPT ( Products, Products[product_id] ) )
RETURN
DATEDIFF ( LastSale, MAX ( 'Date table'[date] ), DAY )
```

### 5) Capital muerto (stock “sin rotación”)
Define umbral (ej. 60/90/120 días) según industria.
```DAX
Capital Muerto (90d) =
CALCULATE (
    [Capital Inmovilizado],
    FILTER ( VALUES ( Products[product_id] ), [Dias Sin Venta] >= 90 )
)
```

## Productos nuevos vs forecast (3 meses)

**Ventas 3M (por producto)**
```DAX
Ventas 3M =
CALCULATE (
    [Ventas Netas],
    DATESINPERIOD ( 'Date table'[date], MAX ( 'Date table'[date] ), -3, MONTH )
)
```

**Variación vs forecast (valor)**
```DAX
Var vs Forecast =
[Ventas 3M] - SUM ( Products[forecast_3m_value] )
```

**% productos bajo forecast**
```DAX
% Productos Bajo Forecast =
DIVIDE (
    COUNTROWS ( FILTER ( VALUES ( Products[product_id] ), [Var vs Forecast] < 0 ) ),
    DISTINCTCOUNT ( Products[product_id] )
)
```
