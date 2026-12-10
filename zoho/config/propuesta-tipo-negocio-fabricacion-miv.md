# Tipo de Negocio "Fabricación" dentro de MIV (Inamar Vapor) + genéricos

Pedido 2026-12-09/10. Alternativa elegida en vez de crear una UN nueva
(ver `plan-nueva-un-clon-miv.md`, descartado).

## Definiciones de Simón (2026-12-10)
- Nombre del Tipo de Negocio: **Fabricación**.
- Productos genéricos: **los crea Simón**.
- Al ganar: basta con **Cerrada Ganada**. **Sin Orden de Venta y sin ERP.** Todo nativo CRM.

## Hallazgo clave: MIV ya no pasa por el ERP

Relevado en Producción (2026-12-10):
- Cotizaciones MIV por fase: Enviada 161, Creada 63, Cerrada Perdida 7, Actualización de oferta 2,
  **Cerrada Ganada 0**.
- Oportunidades MIV: **Cerrada Ganada 34** (además Cotización Enviada 95, Cerrada Perdida 76,
  Declinada 33, Creada 27, Negociación 16, Actualización oferta 4).
- **Órdenes de venta MIV: 0.**

→ MIV gana en la **Oportunidad** ("Ganar Oportunidad"), nunca usa "Confirmar la Cotización"
(la transición que crea la OV y la manda al ERP). Fabricación hereda ese mismo camino, así que
**no hay que tocar el Plan de acción ni cortar ningún envío al ERP**.

## Cómo está armado el Tipo de Negocio
- Campo `L_nea` (Tipo de Negocio) en Oportunidades/Cotizaciones/OV → lookup a
  **Tipos de Negocio por UN** (`L_neas_porUN`), que tiene solo **Nombre + UN**.
- El lookup filtra por la UN de la Oportunidad, y el Client Script ya muestra el campo para
  Inamar Vapor → el registro nuevo aparece solo.
- Tipos de Negocio actuales de MIV: Vapor Proyecto Equipos y Calderería, Vapor Proyecto Equipos
  Procesos, Vapor GLP, Vapor Proyecto Izaje.

## Pasos en Sandbox

1. **Tipo de Negocio**: Tipos de Negocio por UN → Nuevo → Nombre `Fabricación`, UN `Inamar Vapor`.
   (Opcional: para seguir el estilo de los otros, `Vapor Fabricación`.)
2. **Genéricos** (Simón): Productos → Nuevo, uno por genérico:
   - Nombre **sin alusión a MIV** (pedido de Simón): `Genérico Fabricación - …`. Empezar por
     "Genérico" porque ya hay productos ERP llamados "FABRICACION …": buscando
     "Genérico Fabricación" salen solo los 5.
   - Código: **`FABGEN-01` a `FABGEN-05`** (sin MIV). Verificado en Producción 2026-12-10: no existe
     ningún código `FABG…`. Evitar `FAB-`/`FABR-`/`FAB04-`: ya usados por productos del ERP.
   - Precio 1 (el vendedor lo cambia en la línea), Activo = sí.
   - En la relación **UN** del producto, agregar **Inamar Vapor** (si no, puede no salir al cotizar MIV).
3. **Prueba de punta a punta** con un usuario Vendedor MIV:
   - Crear Oportunidad, UN Inamar Vapor → en Tipo de Negocio aparece **Fabricación**.
   - Generar Cotización → buscar "Fabricación" en productos → aparecen los genéricos; cambiar
     descripción y precio en la línea; guardar y enviar.
   - En la Oportunidad, **Ganar Oportunidad** → queda **Cerrada Ganada**.
   - Confirmar que **no** se creó Orden de Venta.
4. Revisar vistas/informes de MIV por Tipo de Negocio (si filtran por los 4 actuales, sumar Fabricación).

## Ficha de cada genérico (revisada 2026-12-10 contra productos reales)

Comparado con genéricos existentes (88888888 Inamar Izaje, 9999999 Maquinaria) y productos
reales de Inamar Vapor (RUT 93751000-4, SKU `[VAP]…`):

| Campo | Valor |
|---|---|
| Código de Producto | `FABGEN-01` … `FABGEN-05` |
| Código Emaresa SKU | `[VAP]FABGEN-01` (prefijo = empresa, como todo Inamar Vapor; no `[FAB]`) |
| Nombre | `Genérico Fabricación - <servicio>` |
| RUT de Empresa | 93751000-4 |
| Producto Activo | ✔ |
| Línea de Negocio | FICTICIA |
| Producto Ficticio | ✔ |
| Precio Mínimo de Venta | 0 (como los otros genéricos) |
| Unidades de Negocio | Inamar Vapor |
| Moneda Original | CLP |
| Precio en Moneda Original | 1 |
| Precio por unidad | 1 |
| Gravable | ☐ (los productos de Inamar Vapor y el genérico de Izaje van sin impuesto en el producto) |
| Impuesto | Ninguno |

## Lista definitiva de genéricos (Simón, 2026-12-10)

| Código | SKU | Nombre |
|---|---|---|
| FABGEN-01 | [VAP]FABGEN-01 | Genérico Fabricación - Servicio mecanizados |
| FABGEN-02 | [VAP]FABGEN-02 | Genérico Fabricación - Estructuras |
| FABGEN-03 | [VAP]FABGEN-03 | Genérico Fabricación - Cilindrados |
| FABGEN-04 | [VAP]FABGEN-04 | Genérico Fabricación - Corte plasma |
| FABGEN-05 | [VAP]FABGEN-05 | Genérico Fabricación - Overhaul |

Se crean clonando FABGEN-01. Al clonar, cambiar **Código, SKU y Nombre**, y revisar que
**Unidades de Negocio** siga con Inamar Vapor y que **ID Creator** quede vacío (si se copia,
la sincronización con Creator podría pisar el producto original).

## Paso a Producción
Repetir 1 y 2 (los registros no viajan con el despliegue del Sandbox). El registro del Tipo de
Negocio lo puedo crear yo con OK de Simón; los genéricos los crea Simón (o los cargo yo si pasa la lista).

## Esfuerzo
~2–3 horas en Sandbox + ~1 hora en Producción.
