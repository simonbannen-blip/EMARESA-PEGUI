# Propuesta: transición maestra "Ganar sin ERP" en Cotizaciones (solo administradores)

**Estado:** propuesta — pendiente que Simón la arme en Zoho (Plan de acción / Blueprint de Cotizaciones). Probar primero en Sandbox.
**Fecha:** 2026-12-16

## Qué se pidió

Un botón **igual a "Volver a Creada"** (transición común, solo administradores,
disponible desde cualquier fase), pero que deje la Cotización **Cerrada Ganada
de inmediato** y **sin enviarla al ERP**.

## Por qué no manda al ERP

El envío al ERP no lo hace la fase "Cerrada Ganada" en sí, sino la función
**"Crear Orden de Venta"** que está en la pestaña **DESPUÉS** de la transición
"Confirmar la Cotización". Una transición nueva que llegue a Cerrada Ganada
**sin** esa función no genera Orden de Venta ni integra con el ERP (mismo
patrón ya usado en "Ganada por B2b", 2026-07-30).

## Qué es

| Dato | Valor |
|---|---|
| Módulo | Cotizaciones — Plan de acción "Gestión de Cotizaciones" |
| Nombre | **Ganar sin ERP** |
| Tipo | **Transición común** (casilla "Transición común" + "Incluir todos los estados") |
| Desde | Todas las fases abiertas — **desmarcar** Cerrada Ganada y Cerrada Perdida |
| Hacia | **Cerrada Ganada** |
| Quién la ve (ANTES → Propietarios) | Solo los usuarios administradores, uno por uno (los mismos que en "Volver a Creada") |
| Criterios | Ninguno |
| DURANTE | **Nota obligatoria "Motivo"** (deja rastro de por qué se ganó sin ERP). Opcional: Orden de Compra |
| DESPUÉS | **Vacío** — NO agregar "Crear Orden de Venta" (es la diferencia clave) |

## Cómo armarla

1. Configuración → Automatización → Plan de acción → abrir el de **Cotizaciones** → Editar.
2. Botón **"Transición común"**.
3. Desde: "Incluir todos los estados" y luego desmarcar Cerrada Ganada / Cerrada Perdida.
   Hacia: **Cerrada Ganada**. Nombre: **Ganar sin ERP**.
4. **ANTES** → Propietarios → ícono de persona → elegir los usuarios administradores.
5. **DURANTE** → agregar **Nota** obligatoria.
6. **DESPUÉS** → no agregar nada.
7. Guardar → **Publicar**.

## Prueba (Sandbox)

- Con un admin, abrir una cotización en una fase intermedia (ej. Creada o
  Pendiente de Aprobación) → debe verse el botón "Ganar sin ERP" → usarlo.
- Revisar que la cotización quede **Cerrada Ganada** y en la cronología:
  **no** aparece "Crear Orden de Venta", **no** se crea Orden de Venta en
  la lista relacionada.
- Con un vendedor → el botón **no** debe aparecer.

## Ojo

- **Reglas de flujo que miran "Fase = Cerrada Ganada"** igual se disparan
  (el botón cambia la fase). Revisar en Reglas de flujo de Cotizaciones que
  ninguna llame a una función de ERP/Orden de Venta; si alguna lo hiciera,
  agregarle la condición de que no aplique a este caso.
- Al no crear Orden de Venta, **no** habrá Nro Pedido ERP: el Flow de mail a
  Crédito y Cobranza (dispara con ese número) **no** se envía — esperado.
- La Oportunidad **no** se gana sola por esto (salvo que exista una regla que
  sincronice): si se necesita, usar "Ganar Oportunidad" en la Oportunidad.
- Si se quisiera reabrir/re-ganar cotizaciones cerradas, se puede incluir
  Cerrada Perdida en "Desde" — decidir.
