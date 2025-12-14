# Build steps — cómo reproducir la demo

## Requisitos
- Power BI Desktop (Windows)
- Excel (o equivalente)

## Pasos
1. Abre `pbix/demo_dashboard.pbix`.
2. Si Power BI te pide ruta del dataset:
   - Ve a **Transform data** → **Data source settings** → cambia la ruta al archivo:
     - `data_sample/sample_dataset.xlsx`
3. En Power Query:
   - Corrige `InventoryMovements[quantity]` (reemplaza el valor no numérico por null/0 y convierte a número).
   - Normaliza `Products[category]` a: `snacks`, `beverages`, `frozen`.
4. Cierra y aplica (Close & Apply).
5. Revisa relaciones:
   - Sales ↔ Clients por `client_id`
   - Sales ↔ Products por `product_id`
   - InventoryMovements ↔ Products por `product_id`
   - Products ↔ Providers por `provider_id`
   - Crea una `Date table` y relaciónala con Sales/InventoryMovements por fecha.
6. Valida números:
   - Ventas Netas = suma de `Sales[total_sale]` (con filtros).
   - Margen % = Utilidad Bruta / Ventas Netas.
   - Stock Unidades = acumulado de InventoryMovements.
7. Exporta assets:
   - Capturas de páginas (ya incluidas en `/assets`).
   - (Opcional) video/GIF corto mostrando filtros.

## Checklist de calidad para entrevistas
- ¿Existe “single source of truth” para nombres? (usar dimensiones, no textos en hechos)
- ¿Las medidas dependen del contexto de fecha?
- ¿Los outliers (rotación absurda) se explican o se marcan como data issue?
