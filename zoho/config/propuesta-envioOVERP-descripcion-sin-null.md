# Propuesta: quitar el "- null" de la descripción en el envío de OV al ERP

**Fecha**: 2026-12-14 · **Estado**: propuesto — lo aplica Simón en el CRM (función standalone)
**Función**: `standalone.envioOVERP(String id)` (Configuración → Funciones)
**Caso**: `../pipeline/caso-json-erp-ov-texto-null.md`

## Causa encontrada en el código

```
item.put("description",prod.get("Product_Name") + " - " + prod.get("Descritpion"));
```

1. **Error de tipeo**: dice `"Descritpion"` en vez de `"Description"`. Ese campo no existe,
   así que **siempre** devuelve vacío → **todas** las OV llegan al ERP con "- null",
   aunque el producto tenga descripción.
2. Aunque se corrija el tipeo, si el producto no tiene descripción (como el 4241000000400)
   seguiría saliendo "- null", porque la línea no revisa si hay texto.

## Cambio propuesto (reemplazar solo esa línea)

```
		descProd = ifnull(prod.get("Description"),"").toString().trim();
		descripcion = prod.get("Product_Name");
		if(descProd != "")
		{
			descripcion = descripcion + " - " + descProd;
		}
		item.put("description",descripcion);
```

Resultado: "NOMBRE PRODUCTO - descripción" si el producto tiene descripción; si no, solo
"NOMBRE PRODUCTO". Nada más de la función cambia.

## Cómo probar

Guardar → botón "Ejecutar" de la función con el id de una OV ya enviada (ojo: **la vuelve a
mandar al ERP**). Más seguro: probar con la próxima OV real y revisar el JSON/`Detalle de Log ERP`.

## Aparte (no aplicado, solo anotado)

`comments` se arma como `notas + " || " + Informaci_n_adicional_del_Despacho + " ||"`; si
no hay notas ni info de despacho sale " || null ||". Se puede limpiar igual, pero antes
conviene confirmar con el proveedor del ERP que no dependa de los "||".
