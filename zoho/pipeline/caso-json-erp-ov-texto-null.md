# Caso: el JSON de la OV al ERP llega con textos "- null" / "|| null ||"

**Fecha**: 2026-12-14 · **Estado**: causa confirmada en el código — ver `../config/propuesta-envioOVERP-descripcion-sin-null.md`

> **Actualización**: Simón pasó la función `standalone.envioOVERP`. La descripción se arma con
> `prod.get("Descritpion")` (**error de tipeo**, debía ser `Description`) → siempre null en todas
> las OV. `comments` = notas de la cotización + " || " + `Informaci_n_adicional_del_Despacho` + " ||".

## Síntoma

JSON enviado al ERP por la OV **OV-COT-CONST-null-5426** (id 5404724000646998286,
Minera Florida, vendedor Cesar Valladares, `Nro_Pedido_ERP` 5193848):

- `details[].description`: `"BPM PP GEOTEXTIL FCN-400/R:4*50=200 M2 - null"`
- `comments`: `" || null ||"`

## Diagnóstico

La función que arma el JSON (corre con el usuario *Infraestructura Emaresa*, no está
en este repo) **pega varios campos con texto fijo** ("nombre - descripción",
"a || b || c"). Cuando uno de esos campos está vacío en el CRM, Deluge lo convierte
en la palabra literal `null` al concatenarlo.

En el registro, los campos vacíos son justamente:

| Parte del JSON | Se arma con | Valor en la OV |
|---|---|---|
| `description` | Nombre del producto + " - " + **Descripción de la línea** (`Ordered_Items.Description`) | Descripción = vacío → "- null" |
| `comments` | 3 campos unidos con " \|\| " (probablemente Descripción / Indicaciones de Entrega / Información adicional del Despacho) | todos vacíos en la OV |

Los otros `null` del JSON (`hes`, `city`, `postalCode`, `dpto_Office_Store`,
`observations`) **no son error**: son campos vacíos enviados como nulo real, que es
lo correcto.

Bonus, mismo origen: el asunto `OV-COT-CONST-null-5426` / `COT-CONST-null-5426`
también tiene un "null" en medio (una pieza del nombre de la cotización viene vacía).

## Detalle: la descripción del producto (foco de Simón)

`description` = **Nombre del producto** + `" - "` + **Descripción**. Verificado que la
segunda parte está vacía en los 3 lugares de donde podría salir:

- Línea de la OV (`Ordered_Items.Description`): vacía
- Línea de la cotización COT-CONST-5426 (`Quoted_Items.Description`): vacía
- Ficha del producto 4241000000400 (`Products.Description`): vacía

Ninguno de los 3 tiene texto, así que la función escribe "null" al pegarlo. Le pasará a
toda OV cuya línea no tenga descripción escrita (lo normal: el campo casi nunca se llena).

Parche temporal (sin tocar la función): escribir algo en la descripción de la línea antes
de convertir la cotización — saldría "Producto - ese texto". No recomendado como
solución definitiva.

## Solución (para quien mantiene la función de integración)

Reemplazar cada campo concatenado por su versión "vacío si es nulo", p. ej. en Deluge:

```
desc = ifnull(item.get("Description"),"");
descripcion = producto + if(desc != "", " - " + desc, "");
```

y para `comments`, unir solo las partes que tengan contenido (o usar `ifnull(x,"")`
en cada una). No hay nada que cambiar en la configuración del CRM.

Pendiente: confirmar con el proveedor/TI qué 3 campos exactos forman `comments`.

## Nota aparte

`units` = 9600 vs `realUnits` = 2800 en este mismo JSON es otro problema ya
documentado: ver `caso-cot-const-5426-unit-9600-arrastrado.md` y
`../config/propuesta-unit-igual-cantidad-al-clonar.md`.
