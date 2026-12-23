# Caso 23-12-2026: oportunidades sin número y cotizaciones pegadas en "Pendiente de revisión"

Estado: **abierto**. Solo lectura; nada cambiado en el CRM. Horas de Chile, revisado hasta las 11:30.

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

## Causa: conexión `zcreator` sin autorización
Captura de fallas enviada por Simón (23-12, hasta las 11:31):
- SB Completar Nro Oportunidad (11:26) y SB Reprocesar Actua... (11:31):
  `UnAuthenticated Connection: zcreator`. Es la conexión del CRM con Creator.
- SB Validar Cotizacion y SB Validar cierre de c... (línea 5), SB Verificar Empresa (línea 13): error
  genérico `{0}`. Probablemente la misma conexión (mismo inicio), sin confirmar: falta ver el código.
- No se sabe por qué perdió la autorización (posibles: cambio de clave, acceso revocado, usuario desactivado).

## Solución propuesta
1. Reautorizar la conexión `zcreator` en Configuración > Conexiones, con la misma cuenta que la autorizó antes.
2. Con las funciones andando, pulsar "Revisar Cotización" una vez en cada cotización.
3. En la lista de fallas, "Volver a ejecutar" solo SB Completar Nro Oportunidad, una vez por oportunidad; probar primero con una. No inventar correlativos (riesgo de duplicar).
4. No usar "Transición 1" ni "Ganar sin ERP" como atajo.
Todo cambio en el CRM requiere el OK de Simón.
