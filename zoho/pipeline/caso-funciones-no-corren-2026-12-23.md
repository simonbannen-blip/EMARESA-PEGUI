# Caso 23-12-2026: oportunidades sin número y cotizaciones pegadas en "Pendiente de revisión"

Estado: **parcialmente recuperado (12:39)**; la validación sigue fallando con Manuel Ortiz y faltan numerar 5 oportunidades. Las conexiones las reautorizó Simón;
Claude no cambió nada en el CRM. Horas de Chile. El detalle de abajo es de las 11:30 y el seguimiento está al final.

## Qué pasa
Son dos síntomas de una misma falla: varias funciones automáticas del CRM no figuran ejecutadas
desde algún momento entre las 11:03 y las 11:08. No es un problema de los datos ni de los vendedores.

- Última oportunidad numerada: `261223-OP-CONST-159-006545` (11:03:38).
- Las 4 creadas después quedaron sin nombre ni número:

| Id | Nombre | Hora | Cliente |
|---|---|---|---|
| 5404724000650233076 | OP-REN | 11:08:42 | PRIZE PROSERVICE |
| 5404724000650253041 | OP-II | 11:13:04 | COMPAÑIA PAPELERA PACIFICO |
| 5404724000650253052 | OP-II | 11:17:30 | COMPAÑIA PAPELERA PACIFICO (¿duplicada?) |
| 5404724000650253059 | OP-II | 11:26:53 | MINERA DOÑA INES DE COLLAHUASI |

- `COT-CONST-465-5627` (Validar 11:09:50, unas 12 veces Revisar) y `COT-CONST-466-5571`
  (Validar 11:21:39, 4 veces Revisar): "SB Validar Cotizacion" nunca figura en la línea de tiempo.
  Esa función escribe Detalle Revisión, por eso está vacío.
- Comparación: `COT-CONST-466-5626`, mismo vendedor, 10:33: la función corrió y se cerró ganada.
  Un rechazo real sí deja motivo (ej. `COT-CONST-466-5577`: cliente bloqueado).

Funciones ausentes: SB Completar Nro Oportunidad, SB Verificar Empresa, SB Validar Cotizacion,
SB Enviar Fase Cotizacion a Creator, SB Validar cierre de cotizacion SSTT.
Siguen figurando: SB Validar Importe Oportunidad, vendedorSecundarioCotizacion.

## Antecedentes
Siete oportunidades anteriores sin número desde mayo (nombres buscados: REN, II, CONST, FER, IYF, MIV).
Las del 26-10 y 23-11 fueron aisladas: la siguiente se numeró bien a los pocos minutos.
Hoy van 4 seguidas, así que es más grave. Las antiguas siguen sin número: no se reparan solas.

## Causa: conexiones sin autorización (`zcreator` confirmada, `zoho_crm` probable)
Captura de fallas enviada por Simón (23-12, hasta las 11:31):
- SB Completar Nro Oportunidad (11:26) y SB Reprocesar Actua... (11:31):
  `UnAuthenticated Connection: zcreator`. Es la conexión del CRM con Creator.
- **Corrección con el código a la vista** (`zoho/reference/funciones/SB-Validar-Cotizacion-2026-12-23.deluge`):
  SB Validar Cotizacion no usa `zcreator`, usa solo la conexión `zoho_crm`. La línea 5 es su primera
  consulta con ella (leer la cotización), antes de revisar cliente, crédito o stock.
- Lo más probable es que `zoho_crm` también esté sin autorización (el error `{0}` no lo dice explícito).
  Si cayeron dos conexiones juntas, sospechar de la cuenta que las autorizó.
- SB Validar cierre de c... también usa `zoho_crm`; SB Verificar Empresa: código no visto.
- 11:42: otra OP-II sin número (5404724000650290001), van 5. COT-CONST-465-5627 sigue sin motivo tras 11:39.
- Causa muy probable: cambio de contraseña de la cuenta Infraestructura Emaresa. Zoho avisa que la clave
  usada es "una contraseña anterior". Falta confirmar la hora del cambio y que esa cuenta autorizó las conexiones.

## Solución propuesta
1. Reautorizar las conexiones `zcreator` y `zoho_crm` en Configuración > Conexiones, con la misma cuenta que la autorizó antes.
2. Con las funciones andando, pulsar "Revisar Cotización" una vez en cada cotización.
3. En la lista de fallas, "Volver a ejecutar" solo SB Completar Nro Oportunidad, una vez por oportunidad; probar primero con una. No inventar correlativos (riesgo de duplicar).
4. No usar "Transición 1" ni "Ganar sin ERP" como atajo.
Todo cambio en el CRM requiere el OK de Simón.

## Mejora opcional (no aplicada)
Que SB Validar Cotizacion, si falla esa primera consulta, escriba un aviso en Detalle Revisión en vez de
quedar en silencio. Requiere probarse antes de publicar.

## Seguimiento 12:20
- CRM: `zcreator` y `zoho_crm` reautorizadas. Las oportunidades nuevas se numeran y las 2 cotizaciones se validaron.
- Cotizador (Creator): falla al abrir "Generar Cotizaciones" desde una oportunidad. Probable: la conexión
  `zoho_crm` propia de Creator también perdió la autorización. Reautorizarla con la cuenta de infraestructura.
- Pendiente: numerar las 5 oportunidades de 11:08 a 11:42 y confirmar la validación con Manuel Ortiz.

## Cierre parcial 12:38
- Cotizador recuperado: COT-REN-7890, COT-CONST-376-5630 y COT-CONST-466-5631 creadas con vendedor y oportunidad.
- `zoho_crm` del CRM corre con vendedores (Cristian Nuñez, 12:27:31).
- Pendiente: numerar las 5 oportunidades de 11:08 a 11:42.
- Al cambiar la clave de infraestructura: reautorizar `zoho_crm` y `zcreator` (CRM) y `zoho_crm` (Creator).
- **Sigue abierto:** con Manuel Ortiz la validación no corre (COT-CONST-466-5631, 12:38:32 y 12:38:40).

## Propuesta: reparar la oportunidad usada en la prueba (espera OK)
1. Simón o Manuel: "Perder Cotización" en COT-CONST-466-5631.
2. Oportunidad 261223-OP-CONST-466-006541 (5404724000650210742): Fase = Cerrada Ganada, cierre 23-12-2026,
   como estaba con COT-CONST-466-5626 a las 10:34. Revisar antes cómo la dejó el paso 1.
