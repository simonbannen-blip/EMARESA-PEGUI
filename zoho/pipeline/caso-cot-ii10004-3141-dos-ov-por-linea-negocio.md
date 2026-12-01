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

## Verificación: ¿por qué "no siempre pasa"? (2026-12-01)

Simón comentó que no siempre se generan varias OV. Revisé todas las OV
creadas desde una cotización desde 2026-09-01 (983 cotizaciones):

| UN | Cotizaciones con 1 OV | con 2 OV | con 3 OV |
|---|---|---|---|
| Construcción | 631 | 0 | 0 |
| Inamar Izaje | 293 | 23 | 1 |
| Agroforestal y Jardines | 29 | 0 | 0 |
| Industria y Ferretería | 6 | 0 | 0 |

- **Solo Inamar Izaje se divide.** Las otras UN siempre generan una OV.
- En Inamar, revisé las 14 cotizaciones recientes (5–25 nov) que tenían varios
  productos y generaron **una sola** OV: en todas, los productos eran de la
  **misma** Línea de Negocio (todos 0001, todos 0002 o todos 0003). El resto de
  esa muestra eran cotizaciones de un solo producto.
- Es decir, la regla se cumple siempre: **Inamar + productos de líneas distintas
  → una OV por línea**. Si todos los productos son de la misma línea, queda una
  sola OV, y por eso parece que "a veces sí y a veces no".
- Líneas de Inamar vistas: 0001 (eslingas, grilletes, cáncamos, arneses,
  imanes, cables), 0002 (portacables, conductores, alimentación Metreel/Conductix),
  0003 (repuestos de tecles/puentes: ABUS, Kito, botoneras, relés).

## Verificación completa: ¿líneas distintas = siempre varias OV? (2026-12-01)

**Inamar Izaje — 317 cotizaciones con OV desde sep-2026, revisadas todas**
(líneas distintas de productos vs. cantidad de OV):

| Líneas distintas en la cotización | Cotizaciones | OV generadas |
|---|---|---|
| 1 | 293 | 1 OV (todas) |
| 2 | 23 | 2 OV (todas) |
| 3 | 1 | 3 OV |

Cero excepciones: en Inamar, **N líneas distintas = N OV, siempre**.

**Otras UN — no se dividen aunque mezclen líneas.** Ejemplos con líneas
mezcladas y una sola OV:
- Industria y Ferretería: COT-IND-0233 (390-1 + 390-2), COT-IND-0244 (390-1 + 390-3).
- Agroforestal y Jardines: COT-AyF-0108, 0109, 0110, 0111, 0114, 0116 (110-3 + 110-22).
- Construcción: en la muestra revisada (16 cotizaciones recientes) todas tenían
  una sola línea, así que no hay ejemplo de mezcla; en todo caso nunca generó
  más de 1 OV (631 de 631).

Conclusión: la división por línea es **exclusiva de Inamar Izaje** (la función
del Blueprint "Confirmar Cotización Izaje").

## "Las OV no llegan" (2026-12-01)

Simón reporta que las 2 OV de esta cotización no llegan (al ERP).

Lo que muestra el CRM:
- Ambas OV (5404724000641277637 y 5404724000641241488) se enviaron al ERP el
  30-11 a las 10:55 y el ERP respondió **OK** en las dos:
  `{"result":true,"message":"Order added successfully.","status":200}`.
- Ninguna tiene Nro Pedido ERP y ambas siguen en estado "Creada".
- No existe ningún pedido de vuelta desde el ERP para el cliente MANUEL MERINO
  GAMONAL (las únicas OV de esa cuenta son estas dos).

Contexto general de Inamar (clave para leer el caso):
- **Las 851 OV de Inamar creadas desde cotizaciones están todas en "Creada" y
  sin Nro Pedido ERP**, aunque el ERP haya respondido OK. En Inamar el ERP
  nunca actualiza la OV del CRM.
- Los pedidos reales de Inamar vuelven al CRM como **OV nuevas** con asunto
  "CLIENTE", Origen = ERP y número `IZ000xxxxx`, sin enlace a la cotización.
- En cambio, Construcción/AyF/IyF sí ven el avance en la misma OV (Facturado,
  En ruta, Entregado, etc.).
- Además, entre el 23-11 y el 01-12 hubo 5 OV Inamar con error real de envío
  ("Object reference not set..." / "function error"): 3059, 3086, 3196, 3209, 3204.
  Esta cotización **no** está entre ellas.

Conclusión: desde el CRM el envío salió bien. Si no aparecen en el ERP de
Inamar, hay que revisarlo del lado del ERP / integración (proveedor), con los
datos: OV-20261124-COT-II10004-3141, SO_Number 5404724000641277639 ($76.450,
línea 0002) y 5404724000641241490 ($113.726, línea 0003), enviadas
30-11-2026 10:55. Hipótesis a confirmar con el proveedor: que el ERP rechace
o no procese el segundo pedido por venir con el mismo número/asunto de OV
(ambas se llaman igual).
