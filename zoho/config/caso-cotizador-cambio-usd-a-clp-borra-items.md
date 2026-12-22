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

## Arreglo propuesto (a confirmar con el código)
En vez de borrar las líneas, **convertirlas** con el dólar de la cotización:
- USD → CLP: precio × dólar, redondeado a 0 decimales.
- CLP → USD: precio ÷ dólar, 2 decimales.
- Recalcular Importe, IVA, Subtotal y Total de cada línea (mismo cálculo que
  `cotizador-subform-descuento-on-user-input.deluge`).

Es un cambio en el Cotizador; se prueba primero en el Sandbox de Creator.
Nada tocado.
