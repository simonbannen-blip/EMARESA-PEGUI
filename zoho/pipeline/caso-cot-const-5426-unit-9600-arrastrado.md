# Caso COT-CONST-5426 — "Unit" 9600 cuando el vendedor puso 2800

- Cotización: COT-CONST-null-5426 (id 5404724000646906700), MINERA FLORIDA LTDA., UN Construcción,
  USD, Cerrada Ganada el 14-12-2026 (OV creada).
- Producto: BPM PP GEOTEXTIL FCN-400/R:4*50=200 M2.

## Lo que hay en la línea

| Campo | Valor |
|---|---|
| Cantidad (`Quantity`) | **2.800** ✅ |
| Real Unit (`Real_Unit`) | 2.800 ✅ |
| Precio de lista | USD 1,45 |
| Total | USD 4.060 (= 2.800 × 1,45) ✅ |
| **Unit** (`Unit`) | **9.600** ❌ |

Los 2.800 que puso el vendedor son la **cantidad** y están bien; el monto también.
Solo el campo auxiliar **"Unit"** quedó mal.

## Causa

- La 5426 es un **clon** de COT-CONST-null-5067 (id 5404724000639998066, del 26-11), creada y
  editada por el Cotizador (Creator, usuario "Infraestructura Emaresa", vía API).
- En la 5067 la misma línea tenía `Unit = 9600` (cantidad 1.600, Real Unit 19.000).
- Al clonar y cambiar la cantidad a 2.800, el Cotizador actualizó Cantidad y Real Unit, pero
  **no actualizó "Unit"**: quedó el valor viejo de la cotización original.
- En el resto de las cotizaciones "Unit" siempre es igual a la Cantidad (revisadas 40 líneas
  del 10 al 14-12: todas iguales). Es un arrastre puntual del clon.
- La OV creada también heredó `Unit = 9600` (cantidad 2.800 y total 4.060 correctos).

## Origen del 9.600 (cadena completa)

Todas de MINERA FLORIDA, misma oportunidad 261028-OP-CONST--004541, mismo producto. Cada una
tiene en "ID Cotización Original" a la anterior:

| Cotización | Fecha | Fase | Cantidad | Real Unit | Unit |
|---|---|---|---|---|---|
| COT-CONST-4236 | 28-10 | Creada | **9.600** | — | **9.600** ← origen |
| COT-CONST-4469 | 04-11 | Cerrada Ganada | 19.000 | 19.000 | 9.600 |
| COT-CONST-5067 | 26-11 | Creada | 1.600 | 19.000 | 9.600 |
| COT-CONST-5426 | 14-12 | Cerrada Ganada | 2.800 | 2.800 | 9.600 |

- El 9.600 es la **cantidad real que se cotizó en la 4236** (28-10). Ahí Unit = Cantidad, normal.
- Desde entonces, cada copia hecha por el Cotizador cambió la Cantidad pero nunca "Unit".
- "Real Unit" también se queda pegado a veces (en la 5067 decía 19.000 con cantidad 1.600).

## Pendiente

- Confirmar si el ERP / PDF usa "Unit" para algo (si no lo usa, no hay impacto en la venta).
- Reportar al proveedor del Cotizador: al clonar/editar una línea, "Unit" debe recalcularse
  igual a la Cantidad.
- Corrección del dato (Unit = 2800 en cotización y OV): requiere OK de Simón; la cotización
  está bloqueada (Cerrada Ganada).
