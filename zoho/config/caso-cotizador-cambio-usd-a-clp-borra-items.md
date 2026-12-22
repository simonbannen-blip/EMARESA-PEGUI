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

## Arreglo listo para probar
Script de reemplazo: `zoho/config/creator/cotizador-moneda-on-user-input.deluge`.
- Ya no borra: multiplica Precio Lista, Importe, Subtotal, (Subtotal con Desc.
  Adicional), IVA, Total y en Rental Precio Base / Seguro diario / Total seguro por
  `valor moneda vieja ÷ valor moneda nueva` (CLP = 1, valores de Monedas).
- CLP sin decimales; USD/UF/EUR con 2.
- Activa `calcular` → rehace totales generales y marca de precio mínimo.
- Mismo texto de términos USD para Construcción.

Pasos: Creator → Edit this application → Workflow → Form Workflows →
"Mostrar Valor Moneda != CLP" → reemplazar todo el script → guardar. Probar en
Development/Sandbox antes de publicar.

Pruebas: (1) cotización USD con 2-3 ítems → pasar a CLP → ítems siguen, precios ×
dólar, sin decimales, totales cuadran; (2) volver a USD → vuelve al precio USD
(±redondeo); (3) Rental con seguro; (4) Construcción y otra UN; (5) clon.

Ojo: si un producto tiene precio propio en USD (Moneda Original USD), al
convertir a CLP se usa el dólar del día, no el precio de lista en CLP. Si se quiere
el precio de lista exacto, hay que volver a elegir el producto.

## Arreglo propuesto original
En vez de borrar las líneas, **convertirlas** con el dólar de la cotización:
- USD → CLP: precio × dólar, redondeado a 0 decimales.
- CLP → USD: precio ÷ dólar, 2 decimales.
- Recalcular Importe, IVA, Subtotal y Total de cada línea (mismo cálculo que
  `cotizador-subform-descuento-on-user-input.deluge`).

Es un cambio en el Cotizador; se prueba primero en el Sandbox de Creator.
Nada tocado.
