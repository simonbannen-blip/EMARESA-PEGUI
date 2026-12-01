# Caso COT-II10004-3141 — se crearon dos OV (2026-12-01)

Cotización: `20261124-COT-II10004-3141` (id 5404724000639085065), Inamar Izaje,
MANUEL MERINO GAMONAL, Oportunidad 261112-OP-II-10004-002866, total $190.176.

## Qué pasó

- 30-11 10:55:16 — Claudio Valdes pasa **una sola vez** la transición
  "Confirmar Cotización Izaje" (Blueprint "SB Gestión de Cotizaciones").
- Corre **una sola vez** la función "SB Convertir Orden de Venta x Linea Negocio".
- Esa función crea **una OV por cada Línea de Negocio** de los productos:

| OV (id) | Creada | Producto | Línea de Negocio | Total |
|---|---|---|---|---|
| 5404724000641277637 | 10:55:18 | MET-121B12-03 CARRO PORTACABLE PLASTICO 100/50N (x10) | 0002 | $76.450 |
| 5404724000641241488 | 10:55:20 | BLB-118A04-16 TRANSFORMADOR PS-10 301015 (x1) | 0003 | $113.726 |

Suma = $190.176 = total de la cotización. No hay productos repetidos.
Las dos OV quedaron enviadas al ERP OK ("Order added successfully").

## Conclusión

**No es una duplicación ni un error.** Es el comportamiento diseñado de la
función: la cotización mezclaba productos de dos líneas de negocio distintas,
así que se partió en dos OV (una por línea). No hay nada que corregir ni borrar.

Las dos OV tienen el mismo nombre (`OV-20261124-COT-II10004-3141`), lo que
confunde. Posible mejora (no aplicada): agregar la línea de negocio al nombre
de la OV en la función (ej. `OV-...-3141-L0002`).
