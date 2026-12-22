**Caso:** OV-COT-CONST-376-5516 (id 5404724000649400235), pedido ERP
5194495

**Función:** envioOVERP (Producción, id 5404724000059219994)

**Fecha de revisión:** 21-12-2026. Revisado en vivo en CRM Producción:
código, OV, Stock, Bodega y sus historiales.

# 1. Resumen

La OV llegó al ERP sin bodega (sin el dato inputWarehouse). No es un
problema del cambio de bodega del 03-12-2026, que está en Producción y
funciona como se diseñó. La causa es que la búsqueda de Stock que usa la
función no encuentra el registro de este producto, porque el índice de
búsqueda de Zoho no lo tiene asociado a su Producto. Sin Stock, la
función no puede elegir bodega. Con el código anterior habría pasado lo
mismo.

# 2. El cambio de bodega está en Producción

El código de envioOVERP en Producción es idéntico a enviooverp_NUEVO.ds
(carpeta Zoho_CRM\cambios\2026-12-03_enviooverp_bodega). Coinciden la
huella SHA-256, el tamaño (13.904 bytes) y el número de líneas.

Para esta OV la regla habría elegido la bodega correcta:

- Tipo de Cotización: 1° Selección. UN: Construcción.

- Producto: BOMAG BPR35/60 DH PLACA COMPACT REVER. MOTOR HATZ. Tiene un
  solo Stock en Construcción, en la bodega (21) DIVISION CONSTRUCCION
  (21-210), que es principal y no es de 2ª selección.

- Ni el Stock ni la Bodega tuvieron cambios de UN, bodega o indicadores
  antes del envío. El Stock solo cambió su Stock Disponible a las 09:55,
  después del envío.

# 3. Causa

La función busca el Stock así:

stocks =
zoho.crm.searchRecords("Stock","(UN:equals:…)and(Producto:equals:…)");

searchRecords usa el índice de búsqueda de Zoho, no la base de datos.
Repetí la misma búsqueda por API:

|                                                      |                                         |
|------------------------------------------------------|-----------------------------------------|
| **Búsqueda en Stock**                                | **Resultado**                           |
| UN + Producto (BOMAG)                                | 0 registros                             |
| Solo Producto (BOMAG)                                | 0 registros                             |
| Por nombre del registro (151003)                     | Lo encuentra, y su Producto es el BOMAG |
| UN + Producto, con otros 4 productos de Construcción | Los encuentra todos                     |
| COQL por Producto (BOMAG)                            | Lo encuentra                            |

El registro existe, pero el índice no lo tiene asociado a su Producto.
La lista de Stock llega vacía, no se elige bodega y el envío sale sin
inputWarehouse.

# 4. Qué pasó con la OV

|          |                                                                                                                                                                    |
|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Hora** | **Evento (historial de actividad de la OV)**                                                                                                                       |
| 08:53    | Se crea la OV y se envía al ERP. El ERP responde 500: «Object reference not set to an instance of an object», que calza con la falta de bodega.                    |
| 09:43    | El reenvío automático (reenvioOVERP) responde «Order added successfully». Usa la misma función y la misma búsqueda, así que casi seguro también se fue sin bodega. |
| 09:51    | El ERP devuelve el pedido 5194495 y la OV pasa a ESPERA AUTORIZACION.                                                                                              |
| 10:01    | La OV pasa a PENDIENTE POR PREPARAR.                                                                                                                               |

**Acción inmediata:** revisar en el ERP con qué bodega quedó el pedido
5194495. Si el ERP le asignó una por defecto, corregirla allá.

# 5. Solución propuesta

No depender solo del índice de búsqueda: si searchRecords no trae
registros, buscar con COQL, que lee directo de la base de datos. El
bloque va justo después de la línea 192 de envioOVERP (la línea del
searchRecords):

// Respaldo: el índice de búsqueda puede no tener el Stock; COQL lee
directo de la base

if(stocks.size() == 0)

{

q = Map();

q.put("select_query","select id, Bodega from Stock where UN = " +
ov.get("UN").get("id") + " and Producto = " + prod.get("id") + " limit
50");

r = invokeurl

\[

url :"https://www.zohoapis.com/crm/v8/coql"

type :POST

parameters:q.toString()

connection:"zoho_crm"

\];

if(r != null && r.get("data") != null)

{

stocks = r.get("data");

}

}

- El resto del bloque que elige la bodega no cambia, porque cada
  registro que devuelve COQL trae Bodega con su id.

- Hay que confirmar que la conexión zoho_crm tenga el permiso
  ZohoCRM.coql.READ.

- Se mantiene la regla de conservar el código anterior: no se borra
  nada, solo se agrega el bloque.

# 6. Pruebas en Sandbox

- Reproducir esta OV (1° Selección, Construcción, producto BOMAG): debe
  salir inputWarehouse = 21-210.

- Producto que sí aparece en la búsqueda: debe salir igual que hoy (el
  respaldo no se ejecuta).

- Producto sin ningún Stock: no debe enviar inputWarehouse, igual que
  hoy.

- OV de 2° Selección con stock en bodega normal y de 2ª: debe salir la
  bodega de 2ª.

# 7. Pendientes

- Medir cuántos otros registros de Stock tienen el mismo problema de
  índice, comparando la búsqueda contra COQL en una muestra de productos
  de OV recientes.

- Confirmar con TI qué hace el ERP cuando una OV llega sin
  inputWarehouse.
