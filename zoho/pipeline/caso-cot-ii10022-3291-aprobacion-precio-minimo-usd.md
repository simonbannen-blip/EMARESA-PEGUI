# Caso: COT-II10022-3291 pide aprobación sin tener descuento

Cotización: https://crm.zoho.com/crm/org784807563/tab/Quotes/5404724000644587924
(ASTILLEROS Y MAESTRANZAS DE LA ARMADA, UN Inamar Izaje, vendedor Fabián
Rodriguez, creada 07-12-2026 desde el Cotizador). Revisado 09-12-2026, solo
lectura, sin cambios en el CRM.

## Qué pasa

- Fase "Pendiente de Aprobación", proceso **"UN Inamar Izaje - Aprobaciones"**
  (aprobadores Juan Ortiz, Eduardo Carrillo, Miguel Alarcón, Carlos Oliva,
  Gerardo Pizarro).
- No es por descuento: `Aprobación Descuento` = falso, descuento 0.
- La que se marcó es **`Aprobación Descuento Monto Mínimo`** (precio bajo el
  mínimo). La marcó el Cotizador (Creator) al guardar, 14:47:52.

## Por qué está mal

| Dato | Valor |
|---|---|
| Producto | PERFIL PARA CABLES TIPO FESTOON 32 MM X 4 MT (COND-XA023210) |
| Moneda de la cotización | **USD** (dólar 1.035,9) |
| Precio cotizado | **USD 50** c/u (7 unidades, total USD 350) |
| Precio en pesos | 50 × 1.035,9 = **CLP 51.795** |
| Precio mínimo de venta del producto | **CLP 48.500** |

El precio en pesos está **sobre** el mínimo (+6,8 %), así que no debería pedir
aprobación. El Cotizador compara el **número en dólares (50) contra el mínimo
en pesos (48.500)** sin convertir: 50 < 48.500 → marca "bajo el mínimo".

## No es un caso aislado

- COT-II10022-2584 (09-10, USD, ya Cerrada Ganada): USD 63 y 67 (≈ CLP 61.857
  y 65.785) contra mínimo CLP 55.000 → también quedó marcada sin razón.
- Las cotizaciones USD de Inamar que **no** se marcaron (2619, 2670) usan el
  "Producto genérico", que tiene mínimo 0 — por eso no saltan.
- Conclusión: **toda cotización en USD (o EUR) con un producto que tenga
  precio mínimo en pesos va a caer a aprobación**, aunque esté sobre precio.

## Qué hacer

1. **Ahora, esta cotización**: los aprobadores pueden aprobarla tranquilos —
   el precio está sobre el mínimo.
2. **Arreglo de fondo (proveedor del Cotizador)**: antes de comparar contra
   `Precio Mínimo de Venta`, convertir el precio de la línea a la moneda del
   producto (`Moneda Original`) usando `Cotización de Moneda`
   (precio USD × dólar). Aplica igual a EUR.
