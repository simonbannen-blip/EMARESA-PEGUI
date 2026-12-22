# Caso: OV sin `inputWarehouse` en el JSON al ERP

**Fecha**: 2026-12-21 · **Estado**: APLICADO en Producción (22-12) — respaldo COQL + alerta por correo en `envioOVERP`. Causa confirmada (22-12) — ver sección "Causa real" y
`../config/solucion-envioOVERP-respaldo-coql-stock.md`

## OV

OV-COT-CONST-376-5516 (id 5404724000649400235), Constructora Altius SpA, vendedor
Cristian Nuñez (376), UN Construcción, creada 21-12 08:53 por *Infraestructura Emaresa*.
El ERP la aceptó (`Nro_Pedido_ERP` 5194495, log "Order added successfully").

## Lo que hay en el registro

Todos los campos de "bodega" de la OV están **vacíos**:

| Campo CRM | Valor |
|---|---|
| `Sucursal` (lookup, cabecera) | vacío |
| `Depto_Oficina_Bodega` (cabecera) | vacío |
| `Ordered_Items.Bodega` (línea) | vacío |
| `Tipo_de_Cotizaci_n` | "1° Selección" → este es el que sale como `outputWarehouse` |

Comparación (OV creadas desde el 01-12):
- `Sucursal` solo viene lleno en OV de **Inamar Izaje** (siempre "INAMAR IZAJE SPA -CASA MATRIZ").
  En las de Construcción viene vacío.
- `Ordered_Items.Bodega` está vacío en **todas** las OV del mes.

## Hipótesis

La función arma `inputWarehouse` desde algún campo que en esta OV llega vacío, y cuando
está vacío **omite la clave** (en vez de mandar `null`). El candidato más probable es
`Sucursal`; si es así, a ninguna OV de Construcción le saldría.

## Comparación con una OV que SÍ trajo `inputWarehouse` (21-12)

OV-COT-CONST-465-5493 (id 5404724000648238977), Nautiparts, Walter Uribe, misma UN
Construcción, mismo Tipo de Cotización "1° Selección". Ojo: **también tiene vacíos**
Sucursal, Depto/Oficina Bodega y Bodega de línea → se descarta que salga de esos campos.

Diferencias entre ambas (OV y su cotización):

| Campo | 5493 (sí sale) | 5516 (no sale) |
|---|---|---|
| Términos y Condiciones (`Terms_and_Conditions`) | **"DISPONIBLE"** | vacío |
| Descripción de la línea en la cotización | "7 STOCK" | vacío |
| Tipo de Negocio / Línea | Construcción Repuestos | Construcción Equipos |
| Método de Envío | Envío por pagar en recepción | Envío pago por Emaresa |
| Transportista | PAREDES | DIRECTO EMARESA |
| Despacho | Puerto Montt (Los Lagos) | Santiago (RM) |
| Condición de pago | Efectivo o vale vista (contado) | Crédito simple 30 días |

Candidato más fuerte: **Términos y Condiciones = "DISPONIBLE"** (dato de disponibilidad
de stock) o el **Tipo de Negocio Repuestos** (los repuestos salen de una bodega
específica). Para confirmarlo falta ver qué valor trae `inputWarehouse` en el JSON de la 5493.

## Valor de `inputWarehouse` en la 5493 (JSON pasado por Simón)

`"inputWarehouse": "21-210"` (va al **final** del JSON → la función lo agrega solo bajo
alguna condición).

- **21** = Bodega **"(21) DIVISION CONSTRUCCION"** (módulo Bodegas, id 5404724000038557014).
- **210** = Centro de costo de la UN Construcción (`Centro_de_Costo_UN`, mismo `costCenter` 210).

La 5516 tiene la misma UN y el mismo centro de costo 210 → el dato podría armarse igual;
lo que cambia es la **condición** para incluirlo.

Términos y Condiciones se descarta casi seguro: es texto libre (hay OV con "DIPSONIBLE",
"inmediata salvo previa venta", textos de dólar, etc.), no sirve como condición en código.

**Hipótesis principal**: la función agrega `inputWarehouse` = "21-" + centro de costo solo
cuando el **Tipo de Negocio es Construcción Repuestos** (repuestos salen de la bodega 21);
para Equipos no lo manda (equipos quizá se asignan por serie en el ERP).

Prueba propuesta (sin tocar nada): pedir el JSON de
- **OV-COT-CONST-466-5515** (Repuestos, Términos vacío) → si trae `inputWarehouse`, se confirma Repuestos.
- **OV-COT-CONST-289-5483** o **OV-COT-CONST-130-5490** (Equipos) → no debería traerlo.

Si se confirma, para Equipos es **comportamiento de la función**, no error de datos del CRM:
para que salga hay que pedir al proveedor/TI que cambie la condición en `envioOVERP`.

## Causa real (22-12) — reemplaza la hipótesis "Repuestos"

Análisis del Claude Code del jefe de Simón (con acceso al código de `envioOVERP`),
guardado en `../config/solucion-envioOVERP-respaldo-coql-stock.md`. Verificado por mí
en el CRM el 22-12:

- La función elige la bodega buscando el Stock con `zoho.crm.searchRecords("Stock",
  "(UN:equals:..)and(Producto:equals:..)")`, que usa el **índice de búsqueda** de Zoho.
- Stock del BOMAG (registro **151003**, id 5404724000053180563, bodega (21) División
  Construcción, UN Construcción): **existe** (COQL lo encuentra), pero searchRecords con
  UN + Producto devuelve **0 registros** → el índice no lo tiene asociado al producto.
- Control: la misma búsqueda para el producto de la 5493 (CHAPA DE CONTACTO) sí encuentra
  su Stock (116808, bodega 21) → por eso esa OV sí llevó `21-210`.
- Sin Stock, no se elige bodega y el JSON sale sin `inputWarehouse`. No tiene que ver con
  Repuestos/Equipos ni con Términos y Condiciones (hipótesis descartadas).
- Primer envío 08:53 → ERP respondió 500 "Object reference not set..."; el reenvío
  automático de 09:43 entró (pedido 5194495), probablemente también sin bodega.

**Solución propuesta**: en `envioOVERP`, si searchRecords no trae Stock, buscar con COQL
(lee la base directo). Requiere permiso `ZohoCRM.coql.READ` en la conexión `zoho_crm`.
Probar en Sandbox. **Acción inmediata**: revisar en el ERP qué bodega quedó en el pedido
5194495. Pendiente: medir cuántos otros Stock tienen el mismo problema de índice.

## Prueba del respaldo COQL en Producción (22-12, solo lectura)

Simón creó la función standalone de prueba `pruebaRespaldoStockCOQL` (no envía al ERP) con
UN Construcción + producto BOMAG (5404724000051620264). Resultado en consola:

- `zoho.crm.searchRecords` → 204 → "Búsqueda actual encontró: 0"
- invokeurl COQL (`www.zohoapis.com/crm/v8/coql`, conexión `zoho_crm`) → 200, devuelve el
  Stock 5404724000053180563 con Bodega (21) DIVISION CONSTRUCCION (5404724000038557014)
- "Stock final: 1"

→ El bloque funciona y la conexión `zoho_crm` **ya tiene permiso COQL** (no hubo error de scope).
Control con el producto de la 5493 (5404724000051098384): searchRecords 200 → encontró 1,
bodega 21, **sin ejecutar el respaldo** → los productos que hoy funcionan no cambian. ✔
Pendiente: borrar la función de prueba y aplicar el bloque en `envioOVERP`.

## Pedido ERP 5194495 revisado (22-12)

En el ERP el pedido quedó con `bod_emite: "21"` y `cod_c_costo: "210"` → **bodega correcta**
(21 División Construcción, CC 210). No hay que corregir nada en el ERP para esta OV.
Lectura: aunque el JSON no trajo `inputWarehouse`, el ERP asignó la 21, probablemente
por defecto según UN/centro de costo. El riesgo del bug queda en los casos donde la bodega
correcta **no** es la por defecto (2° Selección / bodega de 2ª, otras bodegas o sucursales).
El arreglo en `envioOVERP` sigue recomendado, pero ya no es urgente por este pedido.

## Respuesta de TI y alerta (22-12)

TI respondió: (1) si la OV llega **sin `inputWarehouse` el ERP la rechaza** y queda con error;
(2) ya existe una alerta del lado de la integración, pero es genérica; (3) prefieren que el CRM
avise con la causa específica, con copia a TI y a Rolando.

Ojo: si sin bodega el ERP rechaza, el **reenvío de las 09:43 sí habría llevado bodega**
(por eso entró con bod_emite 21). El documento del jefe suponía lo contrario.

Agregado a `../config/envioOVERP-con-respaldo-coql.txt`: si la OV queda sin bodega, la función
manda un correo antes de enviar al ERP, distinguiendo "no hay Stock" de "hay Stock pero ninguna
bodega principal calza con el Tipo de Cotización". Destinatarios: para durrutia@ y rceballos@ (TI); copia dcarrascog@ (David) y stirapegui@ (Simón).
Si el reenvío automático reintenta, llega una alerta por cada intento.

## Aplicado (22-12)

Simón pegó y guardó en Producción `envioOVERP` = `../config/envioOVERP-con-respaldo-coql.txt`
(respaldo COQL de Stock + alerta por correo, remitente zoho.loginuserid). Correo de prueba
(`pruebaAlertaOVSinBodega`) llegó OK. Pendiente: confirmar con la próxima OV de Construcción
que traiga `inputWarehouse`; borrar la función de prueba; medir otros Stock con el mismo
problema de índice; aparte, typo "Descritpion" sigue sin corregir.

## Para cerrarlo (histórico)

- Un JSON de otra OV que **sí** traiga `inputWarehouse` (para ver qué valor lleva), o
- el fragmento de `standalone.envioOVERP` donde se arma `inputWarehouse`.

Nada tocado en el CRM.
