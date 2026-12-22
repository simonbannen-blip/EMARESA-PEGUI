# Caso: Jaime Zúñiga (Zona Norte) recibe avisos de aprobación de Zona Sur — Rental

Fecha: 22-12-2026 · Estado: **causa encontrada, pendiente aplicar en Zoho** (lo hace Simón).

## Causa
No es el proceso de aprobación: es la regla de flujo **"Notificar jefe zona Sur Rental"**
(Cotizaciones, id 5404724000594701066), plantilla "Aprobación Rental zona sur".
Su correo tiene dos destinatarios: Eduardo Roldán (correcto) y **Jaime Zúñiga (sobra)**.

## Evidencia (cronología)
- COT-REN-7846 (Zona Sur, German Bravo): aviso 22-12 11:24:16 a eroldan@ y jzuniga@
  (calza con la hora del correo que reenvió Jaime). La aprobación se pidió solo a Eduardo Roldán.
- COT-REN-7837 (Zona Sur, Jaime Cárcamo): mismo aviso a los dos, 22-12 08:52.
- COT-REN-7823 (Zona Centro): aviso solo a Jaime Rojas.
- Roles bien: Jaime = Jefe Ventas Zona Norte; Eduardo = Jefe Ventas Zona Sur.

## Arreglo
Configuración → Automatización → Reglas de flujo de trabajo → Cotizaciones →
"Notificar jefe zona Sur Rental" → Notificación por correo → en "Para" quitar a
jaime zuñiga, dejar a Eduardo Roldán → Guardar. No tocar la regla de Zona Norte.

## Verificar
En la próxima cotización Rental Zona Sur con descuento, la cronología debe mostrar
el aviso solo a eroldan@emaresa.cl.
