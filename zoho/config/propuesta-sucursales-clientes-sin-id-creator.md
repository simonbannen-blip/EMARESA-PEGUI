# Propuesta: sucursales de clientes sin conexión con el Cotizador (ID_Creator vacío)

Estado: **paso 1 aplicado el 24-12-2026 09:32 con OK de Simón** y confirmado: el Cotizador abre bien. Pasos 2 y 3 sin aplicar, requieren OK.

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
