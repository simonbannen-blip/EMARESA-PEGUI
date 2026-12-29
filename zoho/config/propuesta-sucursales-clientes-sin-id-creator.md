# Propuesta: sucursales de clientes sin conexión con el Cotizador (ID_Creator vacío)

Estado: **paso 1 aplicado el 24-12-2026 09:32 con OK de Simón** y confirmado: el Cotizador abre bien. **Paso 2 aplicado el 29-12-2026 08:57-08:58**
(las 155 restantes, a pedido de Simón). Paso 3 (corregir la función) pendiente: falta su código.

## Problema
Al abrir el Cotizador desde la oportunidad 261223-OP-CONST-466-006565 (5404724000650376053) sale "Error occurred please contact
application owner", con Manuel Ortiz y con Simón. No es de la caída de conexiones de hoy.

- La sucursal elegida (5404724000645676189, "...OPTIMIZA SPA- - UN: (210)") tiene `ID_Creator` vacío y
  `Respuesta_Creator` = 3002 "ID_CRM: This value already exists".
- Historial 10-12: 09:31:25 se creó en Creator con ID 4389062000013942192; 09:31:53 el envío corrió otra vez, Creator
  respondió "ya existe" y la función **borró el ID** en el CRM.
- El Cotizador, desde oportunidad, asigna la sucursal con ese ID ("Obtener datos Cliente"). Causa muy probable, por confirmar con la prueba.
- Contraste: 006562 (Construcción Repuestos, sucursal con ID) sí cotizó, 16:32, COT-CONST-467-5640.

## Alcance
157 sucursales sin ID_Creator, las 157 con el mismo mensaje. Las 40 revisadas son de la carga del 10-12 09:30.
Desde el 01-11, la única oportunidad que usa una de ellas es la 006565.

## Propuesta
1. Solo la sucursal 5404724000645676189: `ID_Creator` = 4389062000013942192. Verificar que el ID no se borre de nuevo
   (al editar corre "Enviar Sucursales de Cliente a Creator") y reabrir el Cotizador.
2. Si funciona, recuperar los otros 156 ID desde el historial de cada sucursal y presentarlos para OK aparte.
3. Corregir la función para que no borre el ID cuando Creator responde "ya existe" (falta ver el código).

Alternativa inmediata: usar en la oportunidad la otra sucursal del cliente (5404724000636499509, código QUINTA NORMAL, con ID).
Ojo: la que viene del ERP es la 784834484[1]; revisar antes de cerrar la venta.

## Segundo caso, 28-12-2026: SERVICIOS REIZ LIMITADA (**aplicado el 29-12 08:37 con OK de Simón**; falta probar el Cotizador)
- Oportunidad 261228-OP-CONST-466-006640 (5404724000650376754, Manuel Ortiz), mismo error al abrir el Cotizador.
- Sucursal 5404724000645651121 ("SANTIAGO- - UN: (610)", código 78401147K[1]): `ID_Creator` vacío. Historial 10-12: 09:31:09
  se creó en Creator con ID 4389062000013931200; 09:31:46 el segundo envío lo borró. Ningún otro registro usa ese ID.
- Propuesta: `ID_Creator` = 4389062000013931200, sin disparar flujos (igual que en Optimiza, que el 29-12 conserva su ID).
- Cliente y contacto sí tienen ID de Creator. Alternativa: la sucursal 5404724000651746738 (78401147K[99405], misma dirección,
  creada el 28-12 16:14 desde el ERP), con ID.
- Alcance al 29-12: 156 sucursales sin ID, incluida esta. Es la única oportunidad creada desde el 01-11 que usa una de ellas.
  Se repetirá con las otras 155 hasta recuperarlas (paso 2) y corregir la función (paso 3).

## Paso 2, 29-12-2026: las 155 restantes (**aplicado 08:57-08:58**, Simón pidió el mismo arreglo de REIZ para todas)
- Cada ID se recuperó del historial de su sucursal. El listado con clientes se entregó a Simón en el chat; no está en el repo.
- Antes de escribir: 155 ID distintos y ninguno en uso por otra sucursal. Solo se escribió `ID_Creator`, sin disparar flujos.
- Verificado después: 0 sucursales sin ID y los 155 valores del CRM iguales al listado. Historial revisado en 4: solo ese cambio.
- No probado: abrir el Cotizador con estas sucursales (no se confirmó en Creator que cada registro siga existiendo).
- Mientras no se corrija la función (paso 3): no editar estas sucursales, el ID podría borrarse, y otra carga masiva puede repetir el problema.
