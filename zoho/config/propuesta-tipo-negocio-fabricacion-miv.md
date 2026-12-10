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
   - Nombre que empiece igual, ej. `MIV Fabricación - Genérico …` (así se buscan escribiendo "Fabricación").
   - Código: **`MIVFAB-01` a `MIVFAB-05`** (5 genéricos). Verificado en Producción 2026-12-10:
     no existe ningún código que empiece con `MIVF`. **No usar `FAB…`/`FABR…`**: ya hay
     productos del ERP con esos prefijos (ej. `FABR-00000001 FABRICACION DE GOLILLA…`,
     `FAB04-0003831 FABRICACION EJE…`).
   - Precio 1 (el vendedor lo cambia en la línea), Activo = sí.
   - En la relación **UN** del producto, agregar **Inamar Vapor** (si no, puede no salir al cotizar MIV).
3. **Prueba de punta a punta** con un usuario Vendedor MIV:
   - Crear Oportunidad, UN Inamar Vapor → en Tipo de Negocio aparece **Fabricación**.
   - Generar Cotización → buscar "Fabricación" en productos → aparecen los genéricos; cambiar
     descripción y precio en la línea; guardar y enviar.
   - En la Oportunidad, **Ganar Oportunidad** → queda **Cerrada Ganada**.
   - Confirmar que **no** se creó Orden de Venta.
4. Revisar vistas/informes de MIV por Tipo de Negocio (si filtran por los 4 actuales, sumar Fabricación).

## Paso a Producción
Repetir 1 y 2 (los registros no viajan con el despliegue del Sandbox). El registro del Tipo de
Negocio lo puedo crear yo con OK de Simón; los genéricos los crea Simón (o los cargo yo si pasa la lista).

## Esfuerzo
~2–3 horas en Sandbox + ~1 hora en Producción.
