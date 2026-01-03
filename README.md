# 📊 Power BI Dashboard — Análisis Estratégico 2025 (Distribución LATAM en Australia)

![Cover](assets/cover.png)

## Contexto (historia del caso)
Una empresa ficticia en Australia importa productos de Latinoamérica (snacks, frozen y bebidas) y vende a tiendas de barrio, cafeterías y minoristas.  
El problema: la operación creció, pero el control no. Tenían Excel por todos lados, decisiones reactivas y cero visibilidad consistente sobre:

- **Ventas y margen** (¿qué productos realmente dejan dinero?)
- **Inventario** (¿cuánto capital está muerto / sin rotación?)
- **Clientes** (concentración de ventas, rentabilidad, términos de pago)
- **Proveedores** (riesgo por puntualidad, variación de precios, lead time)
- **Nuevos productos** (lanzamientos sin validación vs forecast)

Este dashboard construye una “vista ejecutiva” para detectar riesgos, pérdidas ocultas y oportunidades priorizadas.

## Entregables
- Reporte Power BI con 6 páginas:
  1) Panorama general  
  2) Inventario y costos ocultos  
  3) Clientes y rentabilidad  
  4) Proveedores  
  5) Nuevos productos (3M vs forecast)  
  6) Recomendaciones estratégicas / plan 90 días  
- Dataset sintético en Excel (reproducible)
- Documentación (diccionario de datos, medidas, supuestos)

## Capturas
- Panorama general: ![Panorama](assets/page_01_panorama_general.png)
- Inventario: ![Inventario](assets/page_02_inventario_costos.png)
- Clientes: ![Clientes](assets/page_03_clientes_rentabilidad.png)
- Proveedores: ![Proveedores](assets/page_04_proveedores.png)
- Nuevos productos: ![Nuevos](assets/page_05_nuevos_productos.png)
- Recomendaciones: ![Recomendaciones](assets/page_06_recomendaciones.png)

## Insights (demo)
> Los valores son ficticios; el objetivo es demostrar análisis.

- **Capital muerto** detectado en SKUs sin rotación (lista priorizada).
- **Concentración de ventas** en pocos clientes → riesgo comercial.
- **Riesgo de abastecimiento** concentrado en proveedores críticos con puntualidad moderada.
- En **productos nuevos**, una parte relevante queda **bajo forecast** → señal de validación previa débil.

## Cómo correrlo
1. Descarga el repo.
2. Abre `pbix/demo_dashboard.pbix`.
3. Ajusta la fuente al Excel `data_sample/sample_dataset.xlsx` si Power BI lo solicita.
4. Revisa instrucciones detalladas en `docs/build_steps.md`.

## Documentación
- Diccionario de datos: `docs/data_dictionary.md`
- Medidas DAX: `docs/dax_measures.md`
- Supuestos/limitaciones: `docs/assumptions_limitations.md`
- Pasos de build: `docs/build_steps.md`

## Nota sobre privacidad
Este proyecto **no usa datos reales**.  
No se publica “Publish to web” para evitar exposición innecesaria y porque esta demo está pensada como repositorio técnico.

## Author
Santiago Pulido Hurtado  
- LinkedIn: www.linkedin.com/in/santiagopulidohurtado97
- Email: santiagopulidohurtado97@gmail.com

---

## English (quick summary)
Power BI portfolio project for a fictional LATAM imports distributor in Australia. Focus: sales & margin, inventory dead stock, customer profitability, supplier risk, and new product performance vs 3‑month forecast. Dataset is synthetic; documentation included.
