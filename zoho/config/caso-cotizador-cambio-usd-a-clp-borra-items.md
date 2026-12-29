# Caso — Cotizador: al pasar una cotización de USD a CLP se borran los ítems

**Reportado:** 18-12-2026 (Simón). Ocurre en el **Cotizador (Zoho Creator)**,
formulario `Generar_Cotizaciones`, al cambiar `Moneda_de_Cotizaci_n` de USD a CLP.

## Causa probable
Creator no está al alcance del MCP (solo CRM), así que falta confirmar con el código.
En Creator, cuando un subformulario se vacía al cambiar un campo, casi siempre es
un script **"Al ingresar datos" (On User Input)** del campo Moneda, que:

1. limpia el subformulario a propósito (`input.<Subform>.clear()` o
   `input.<Subform> = Collection()`), o
2. vuelve a armar las líneas buscando el precio en la **lista de precios de la
   moneda nueva**: si el producto no tiene precio en CLP, la línea no se vuelve
   a agregar.

## Qué necesito de Simón
Creator → app `cotizador` → Editar → formulario **Generar Cotizaciones** →
campo **Moneda de Cotización** → Flujos de trabajo / "Al ingresar datos"
(o en Flujos de trabajo → Formulario → Generar Cotizaciones, el evento
"Al ingresar datos del campo Moneda"). Copiar el script completo.
Si además el campo **Tasa / Cotización de Moneda** tiene script, también.

## Avance 22-12
Simón mandó captura de las propiedades del campo: radio `Moneda_de_Cotizaci_n`
con opciones CLP (por defecto), UF, USD, EUR. Las propiedades no muestran scripts.
Siguiente paso: **"View Field References"** (lista dónde se usa el campo) o
Flujos de trabajo → Flujos de formulario → Generar Cotizaciones → evento
"Ingreso de datos de un campo" (User input of a field) → Moneda de Cotización.

## Causa confirmada (22-12, con el .ds de la app)
Export completo de la app en `zoho/reference/creator/cotizador-EMARESA-2026-12-22.ds`.
Flujo **"Mostrar Valor Moneda != CLP"** (Generar_Cotizaciones, "Al ingresar datos"
de `Moneda_de_Cotizaci_n`, línea ~16069 del .ds). Empieza con el comentario
`//clean subformularios al cambiar de moneda` y hace `clear` de los 6
subformularios (Agroforestal, Construcción, Industria y Ferretería, Rental,
Inamar Izaje, EMATERRA) **cada vez que cambia la moneda**. La única excepción es un
clon que queda en la misma moneda de la cotización original. Es intencional (la persona
que lo armó prefirió que se volvieran a elegir los productos para tomar el precio
en la moneda nueva), no es un error de Zoho.

## Arreglo elegido (v3, 23-12) — mantener productos, precios en cero
Simón prefirió un script más corto: **mantener los productos y dejar solo los precios en
cero** (la v2 que recargaba el precio de lista tenía ~614 líneas; queda en el historial de git).

Script: `zoho/config/creator/cotizador-moneda-on-user-input.deluge` (~245 líneas, reemplaza
todo el flujo "Mostrar Valor Moneda != CLP").
- Mantiene producto, cantidad, descripción, bodega, fecha posible entrega, código cliente,
  % Descuento y % Desc. Adicional, plazo/unidad (Inamar), días/HH/motivos (Rental).
- Precio Lista, Importe, Subtotal, IVA y Total quedan en **0** (Rental: Precio Base y seguro vacíos).
  En 0 y no vacío para que el cálculo de totales (`calcular`) no falle.
- Misma excepción que antes: un clon que queda en la moneda del original no se toca.
- Muestra aviso: "los precios quedaron en cero: vuelve a cargar el precio de cada ítem antes de guardar".

**Cómo recarga el precio el vendedor** (verificado en el .ds):
- Si la UN tiene la funcionalidad **Sobreprecio** activa, Precio Lista es editable: al escribir
  un precio se recalcula la línea, y si escribe **0** el Cotizador carga solo el precio de lista
  en la moneda nueva.
- Si **no** tiene Sobreprecio, Precio Lista está bloqueado: hay que volver a elegir el producto
  en la línea, y eso además reinicia cantidad (1 o múltiplo) y descuento (0).
- Ojo: mientras estén en 0 se marca "Aprobación monto mínimo" (subtotal 0 < mínimo); se
  corrige sola al recargar los precios. No hay bloqueo al guardar con precios en 0.

Corrección 23-12: Creator marcó error al guardar en la línea 65: "Variable C_digo_Cliente does
not exist in ZC_SUBFORM_60". En **Development** la tabla Productos Construcción no tiene el
campo Código Cliente (el .ds exportado sí lo trae → Development y Producción difieren).
Se quitó esa línea. También se pasó a variables propias por tabla (filaAJ, linCC, nuevaRT…).
Ojo: si en Producción sí existe Código Cliente, se perdería al cambiar moneda; se puede volver a agregar al publicar.

Prueba 24-12: el script de moneda ya guarda. Al probar, al elegir Cliente salió
"Error in executing On User Input script of Cliente. Given index 0 is greater than the list
size Line:(16)". **No es el script de moneda**: es el flujo "Obtener Oportunidades Cliente y
Contacto" (línea ~14975 del .ds), línea 16
`idVendedor = vendedor.getJSON("users").get(0).get("id");`. En Development (Sandbox = true)
busca al usuario logueado por email en el CRM Sandbox (conexión zoho_oauth_connection) y no
lo encuentra (usuario no existe en el Sandbox del CRM con ese email, o la conexión responde
error). Sin ese dato no carga oportunidades/contacto, pero se puede seguir probando.
Arreglo opcional (solo protege, no cambia nada si encuentra al usuario):
```
if(vendedor != {} && vendedor.getJSON("users") != null && vendedor.getJSON("users").size() > 0)
{
	idVendedor = vendedor.getJSON("users").get(0).get("id");
}
```

**Causa más probable (24-12, dato de Simón):** el mismo error apareció antes cuando se cambió la
contraseña de la cuenta principal. Cambiar la contraseña invalida la autorización de las
conexiones de Creator con el CRM. En Development se usa la conexión `zoho_oauth_connection`
(CRM Sandbox) → responde error → no viene "users" → falla la línea 16. Producción (`zoho_crm`)
funciona: el 24-12 siguen entrando cotizaciones del Cotizador al CRM (COT-REN-7925 10:11).
Arreglo real: Creator → Edit this application → Settings → Connections →
`zoho_oauth_connection` → volver a conectar/autorizar con la cuenta principal. El parche de
3 líneas sigue siendo útil para que no se caiga si vuelve a pasar.

Pruebas en Development: cotización USD con 2-3 ítems → pasar a CLP → ítems quedan con
precios en 0 y datos intactos → recargar precio (escribir 0 o re-elegir producto) → totales
correctos → guardar y revisar en el CRM. Probar una UN con Sobreprecio y otra sin.

## Versión descartada v2 (22-12 — recargaba precio de lista)
Simón eligió la versión que **mantiene los productos y recarga el precio de lista** en
la moneda nueva (la v1 solo convertía al dólar del día: USD 10 con lista $10.000 y dólar
$1.050 quedaba en $10.500, no en $10.000).

Script: `zoho/config/creator/cotizador-moneda-on-user-input.deluge` (reemplaza todo el
flujo "Mostrar Valor Moneda != CLP").

Por cada línea (Agroforestal, Construcción, Industria y Ferretería, Inamar Izaje, EMATERRA):
1. Precio en la moneda nueva con la misma regla que al elegir el producto:
   precio propio si `Moneda Original` = moneda nueva (`Precio en Moneda Original`);
   si es CLP → `Precio por unidad`; si no → pesos ÷ valor en Monedas.
2. Aplica Dto Base y Dto Adicional del producto + `Desc. Adicional` de la línea
   (descuento especial cliente/canal, ya guardado en %) → Precio Lista.
3. Mantiene cantidad y `Descuento` (%) del vendedor → Importe, Subtotal, IVA, Total.
4. **Precio escrito a mano**: si el Precio Lista actual no coincide con la lista en la
   moneda anterior (solo comparable si venía en pesos o en el precio propio), se respeta y
   se convierte al valor del día. Productos ficticios también se convierten.
5. **Rental**: se convierte al valor del día (su lista es solo en pesos por sucursal, así que
   da el mismo resultado si el dólar no cambió desde que se eligió el producto).
- Técnica: como el resto de la app, rearma cada línea (`Generar_Cotizaciones.<Subform>()`),
  copia todos los campos y reemplaza (clear + insert). No consulta el CRM.
- Al final: activa `calcular` (totales y aprobaciones) y muestra un aviso con cuántos
  ítems quedaron con precio de lista y cuántos convertidos.
- CLP sin decimales; USD/UF/EUR 2 decimales.

Pasos: Creator → Edit this application (Development) → Workflow → Form Workflows →
"Mostrar Valor Moneda != CLP" → borrar el script y pegar el nuevo → Save.

Pruebas en Development:
1. Construcción en USD con un producto con precio propio USD y otro sin → pasar a CLP →
   el primero queda en su lista en pesos exacta, el segundo también (pesos de lista).
2. Volver a USD → el con precio propio vuelve a su USD exacto; el otro = pesos ÷ dólar.
3. Línea con Desc. Adicional (descuento especial) y Descuento del vendedor → se mantienen los %.
4. Línea con precio escrito a mano → se mantiene (convertido) y aparece en el aviso.
5. Otra UN (Industria y Ferretería o Inamar Izaje) y un Rental.
6. Revisar que se conserven bodega, descripción, fecha posible entrega, código cliente.
7. Guardar y revisar que llegue bien al CRM (montos, moneda y tasa).

Errores vistos en el código (no se tocan aquí): EMATERRA al elegir producto calcula
`Importe = precio + cantidad` (debería ser ×); la revisión de precio mínimo compara el
subtotal en USD con el mínimo en pesos; al pasar a USD el texto de términos de Construcción
se agrega de nuevo cada vez.

## Arreglo propuesto original
En vez de borrar las líneas, **convertirlas** con el dólar de la cotización:
- USD → CLP: precio × dólar, redondeado a 0 decimales.
- CLP → USD: precio ÷ dólar, 2 decimales.
- Recalcular Importe, IVA, Subtotal y Total de cada línea (mismo cálculo que
  `cotizador-subform-descuento-on-user-input.deluge`).

Es un cambio en el Cotizador; se prueba primero en el Sandbox de Creator.
Nada tocado.

## Paso a Producción (29-12) — pendiente, nada publicado
Según la ayuda oficial de Creator: se publica Development → Stage → Production; **no se puede volver a una versión anterior**.
No pasan los datos, solo la configuración. En Stage se eligen los componentes (muestra Added / Modified / Deleted).

Antes de publicar:
1. Confirmar la prueba en Development (cambio USD → CLP completo). No hay registro de que se haya terminado: el 24-12 quedó en que
   el script guardaba, pero el error al elegir Cliente interrumpió la prueba.
2. Código Cliente (Productos Construcción): Development no lo tiene y el export del 22-12 sí. La ayuda no aclara qué pasa en Producción
   con un campo que falta en Development: no publicar si aparece como Deleted. Además, el script no lo copia, así que donde exista
   se vaciaría al cambiar la moneda.

Pasos: inicio de Creator → Environments → Publish → Publish to Stage → EMARESA → elegir solo "Mostrar Valor Moneda != CLP"
(Creator agrega solo los componentes relacionados) → revisar la lista → versión Minor → Publish. Probar en Stage.
Después: Publish → Production → elegir esa versión → Publish Now.

Para deshacer: volver a pegar el script original (export .ds del 22-12, línea ~16069) y publicar de nuevo.
