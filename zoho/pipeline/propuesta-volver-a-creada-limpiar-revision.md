# Propuesta: que "Volver a Creada" limpie la revisión (Cotizaciones)

**Estado:** propuesta, pendiente OK de Simón. **Fecha:** 2026-12-24

## Problema
Tras "Volver a Creada" y enviar de nuevo, la cotización en "Enviada" solo ofrece "Perder Cotización": no aparece
"Validar Cotización".

## Causa (confirmada 24-12: al desmarcar la 5632 apareció el botón)
La validación deja `Revisi_n_Realizada` = sí y "Volver a Creada" no lo revierte.
COT-CONST-null-5632 (5404724000650385001), 24-12:
- 09:23:44 Enviada con revisión = no → 09:23:53 "Validar Cotización" funcionó → revisión = sí (09:23:58).
- 09:31 "Volver a Creada" (Simón); 09:43:26 editada; 09:43:44 Enviada con revisión = sí → sin el botón.
Mismo cuadro en COT-CONST-466-5631 (23-12). El MCP no lee el Blueprint: falta confirmar el criterio de la transición.

## Arreglo puntual (5632)
`Revisi_n_Realizada` = no y `Detalle_Revisi_n` vacío, sin disparar flujos. **Aplicado 24-12 09:58 con OK de Simón**; el botón apareció.

## Arreglo definitivo (a mano en Zoho)
Blueprint "SB Gestión de Cotizaciones" → transición "Volver a Creada" → DESPUÉS → Actualización de campo:
`Revisión Realizada` = no seleccionado (y `Detalle Revisión` vacío, si lo permite).

## Alcance
30 cotizaciones, todas de Construcción, en Enviada/Creada con revisión = sí: 5632, 5631, 5181 (Creada) y 27 modificadas
por última vez el 01-12 a las 10:41:16. En esas 27 no se revisó por qué quedaron así.
