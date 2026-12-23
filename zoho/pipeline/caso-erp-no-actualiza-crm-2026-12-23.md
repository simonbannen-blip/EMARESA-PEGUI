# Caso: OV-COT-CONST-130-5629 con error y ERP sin actualizar el CRM (23-12-2026)

Solo lectura; no se cambió nada en el CRM.

## 1. Error de la orden 5629
- OV 5404724000650390094, CARPO Y LAGOS SPA, $8.939.587, creada 14:15:17, enviada al ERP 14:15:21.
- Respuesta real del ERP (historial): `Error adding order: Object reference not set to an instance of an object`, status 500.
  El texto visible (`Error at line : 5 ... 'function error'`) es el último de la cadena y tapa el original.
- El motivo exacto no se ve desde el CRM. Mismo cliente, producto y plazo ya entraron bien (OV-COT-CONST-130-3438),
  y otras OV sin sucursal también, así que esos datos por sí solos no lo explican.
- El error es habitual: de las otras 25 OV de Construcción con error de envío desde el 16-11, 24 tienen Nro Pedido ERP.
  La excepción es OV-COT-CONST-467-5005 (26-11). Un error en el log NO prueba que el pedido no esté en el ERP.

## 2. El ERP dejó de actualizar el CRM a las 11:01:34
- Hasta esa hora entraban pedidos y estados aproximadamente cada 10 minutos.
- Entre 11:01:34 y las 15:20 no hay ninguna OV con origen ERP ni cambio de estado. El 22-12 sí hubo en ese horario.
- Coincide con la caída de conexiones por el cambio de clave de infraestructura@emaresa.cl. Hipótesis: el servicio
  ERP → CRM usa esa cuenta y quedó sin autorización. Lo debe confirmar TI/proveedor.
- Por eso la 5629 y la OV-20261211-COT-II10015-3335 (15:00, error 500) no mostrarían número aunque estén en el ERP.

## Qué hacer
1. TI/proveedor: revisar el servicio ERP → CRM y recuperar lo pendiente desde las 11:01.
2. Buscar en el ERP la 5629 (OC 43971) y la 3335 (OC NAC-2612234) ANTES de reenviar, para no duplicar.
3. Pedir al proveedor la causa del "Object reference not set".

## Nota COT-CONST-465-5627
986198 calza con la numeración de pedidos del ERP (986180 a las 09:41 de hoy): probablemente es un pedido real.
Aún no se puede confirmar en el CRM porque la actualización está detenida.

## Actualización 15:25
- La 5629 se reenvió dos veces con `reenvioOVERP` (15:22:27 y 15:22:46): mismo error 500. Van 3 intentos → al buscarla
  en el ERP, revisar que no esté repetida.
- El ERP sí responde: Rental envió bien 4 cotizaciones después de la caída (COT-REN-7891, 7888, 7897 y 7901, última 15:22).
  Las órdenes de venta CRM → ERP desde las 11:01 son solo 2 (5629 y 3335), ambas con error.
