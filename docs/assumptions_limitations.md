# Supuestos y limitaciones — Demo Power BI (Distribución)

## Qué es (y qué NO es)
- Este proyecto es una **demo de portafolio** con datos sintéticos.
- No pretende “auditar” una empresa real: pretende demostrar **modelado, métricas, storytelling y enfoque operativo**.

## Supuestos principales
- Moneda única (sin FX).
- Ventas netas ya incluyen descuentos (campo `total_sale`).
- Costo unitario se toma de `Products[cost_price]` (no contempla variaciones por lote, flete, aduanas, etc.).
- Inventario se reconstruye desde `InventoryMovements` (stock inicial + importaciones + salidas).

## Limitaciones del dataset (para que no te destruyan en una entrevista)
- No hay devoluciones, mermas, daños, vencimientos ni ajustes de inventario.
- No hay compras detalladas por proveedor (solo “import” en movimientos, sin facturas).
- `InventoryMovements[quantity]` trae 1 error no numérico y valores decimales: requiere limpieza.
- Categorías en `Products[category]` intencionalmente inconsistentes: requiere normalización.
- La métrica de riesgo de proveedores (`risk_score`) es un proxy sintético.

## Riesgos de interpretación (mensaje para el README)
- Las “recomendaciones” dependen de reglas de negocio (umbral de días sin venta, definición de críticos, etc.).
- Sin costos logísticos reales, el margen puede estar sobrestimado.
