# Cadencias en Zoho CRM — qué son, cómo configurarlas y dónde usarlas en Emaresa

Fecha: 2026-12-02 · Estado: **explicación + ideas** (no se tocó el CRM)

## Qué es una cadencia

Una secuencia automática de seguimientos sobre un registro: correos,
llamadas y tareas que se van programando uno tras otro, y que **se
detienen solas** cuando el cliente responde o el registro cambia de
situación. Reemplaza el "acordarse de volver a llamar".

Diferencia con una regla de flujo de trabajo:

| | Regla de flujo | Cadencia |
|---|---|---|
| Pensada para | Avisos internos y cambios de campos | Seguimiento al cliente, paso a paso |
| Reacciona a si el cliente abrió/respondió el correo | No | **Sí** |
| Se corta sola si el cliente contesta o sale de la etapa | No | **Sí** |
| Estadística por paso (abiertos, respondidos) | Limitada | Sí, por cadencia |

Ruta: **Configuración → Automatización → Cadencias**. Disponible en
Enterprise (la edición de Emaresa). Funciona en Posibles clientes,
Contactos, Oportunidades y módulos custom; **Cotizaciones no** → el
seguimiento de cotizaciones se hace a través de la Oportunidad.

## Cómo se configura (las 4 partes)

1. **Módulo y vista de origen** — se elige una *vista personalizada*.
   Todo registro que entra a la vista se inscribe solo; al salir de la
   vista se des-inscribe. (También se puede inscribir a mano desde la
   ficha o la lista.) La vista es la "condición" de la cadencia.
2. **Pasos (seguimientos)** — cada paso es:
   - **Correo** (plantilla, enviado desde el buzón del propietario del
     registro),
   - **Llamada** (queda programada al propietario),
   - **Tarea** (al propietario).
   Cada paso se programa "X días después" del anterior, o **según lo que
   hizo el cliente con el correo anterior**: no abierto, abierto, clic,
   respondido, rebotado. Ej.: "si no abrió en 3 días → llamar".
3. **Cuándo des-inscribir** — al responder el correo, al salir de la
   vista (p.ej. cambió de Fase), al rebotar, o al terminar los pasos.
4. **Horario** — días hábiles, hora de envío, saltar fines de semana.

Requisito práctico: cada vendedor debe tener su correo conectado al CRM
(Outlook/Office 365); si no, los correos de la cadencia no salen a su
nombre.

## Qué de lo ya hecho sirve para cadencias

| Lo que ya existe / está propuesto | Cómo usarlo en una cadencia |
|---|---|
| **Fases de Oportunidad** (Creada, Contactado, Necesita Análisis, Cotización Enviada, Negociación) — la fase "Cotización Enviada" la pone sola la regla de Cotizaciones | Vista "Opps en Cotización Enviada" = origen de una cadencia de **seguimiento de cotización** (idea #5 de ideas-mejora). Al pasar a Negociación/Ganada/Perdida sale de la vista y se corta sola. |
| **Fase "Actualización de oferta"** (Inamar Vapor, Cotizaciones y Opps) | Cadencia corta para Opps en esa fase: tarea "enviar oferta actualizada" a los 2 días, recordatorio a los 5. |
| **Probabilidad de Cierre** (lista de 9 opciones, en Sandbox) | Una vista por grupo → cadencias distintas: *Budget/Estimativa* = seguimiento suave por correo; *A firme* = más llamadas y más seguidas. |
| **Segmento Cliente Asociado** (Oro/Plata/Bronce/Top…) y **Segmento Top automático IyF** | Filtrar la vista por segmento: Top/Oro con llamadas del vendedor, Bronce solo con correos. |
| **Motivo de Pérdida** (existe en Cotizaciones; propuesto en Opps) | "Cliente pospuso la compra/arriendo/proyecto" → cadencia de **reactivación** a 30/60/90 días. Requiere que el motivo exista en Oportunidades. |
| **Aviso KAM** y **Recordatorio Oportunidades** (reglas actuales) | **Se mantienen como reglas** (son avisos internos). La cadencia complementa: ellas avisan al equipo, la cadencia contacta al cliente. |
| **Posibles clientes** — 99,6 % sigue en "Estado Inicial" (ideas-mejora #7) | El caso más claro: vista "Leads en Estado Inicial" → correo de bienvenida día 0, llamada día 1, segundo correo día 3 si no abrió. Al cambiar el Estado sale de la vista y se corta. |
| **Rental — Duración del arriendo** (ideas #11) | Vista "arriendos que terminan en 30 días" → cadencia de extensión/renovación. |
| **Clientes dormidos** (ideas #10) | Vista de Contactos de clientes sin cotización en 6+ meses → cadencia de reactivación. |

## Cuidados antes de activar

- **No apuntar a vistas gigantes**: hay ~8.400 Opps vencidas y ~9.400
  cotizaciones sin movimiento. Si la vista las incluye, se inscriben
  todas y salen miles de correos. Partir con vistas filtradas por
  "Creado/Modificado después de [fecha de activación]" y **una UN piloto**.
- Ideal: limpiar el pipeline vencido antes (ideas #2).
- Probar primero en **Sandbox** con registros propios como cliente.
- Revisar que la Oportunidad tenga **Contacto** con correo (la cadencia
  escribe al contacto, no a la empresa).

## Propuesta de piloto (pendiente de OK)

UN piloto (a elegir) · Oportunidades en "Cotización Enviada" creadas desde
la fecha de activación:

1. Día 2 — Correo "¿Pudo revisar la cotización?" (plantilla nueva).
2. Si no abrió en 3 días → Llamada al vendedor.
3. Día 7 — Correo con resumen/beneficios; si respondió, termina.
4. Día 14 — Tarea al vendedor: "definir: negociar, actualizar o perder".

Des-inscripción: responde el correo o la Oportunidad sale de "Cotización
Enviada".
