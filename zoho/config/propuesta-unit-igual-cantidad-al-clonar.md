# Propuesta — "Unit" siempre igual a la Cantidad (evitar que quede pegado al clonar)

Origen: caso `zoho/pipeline/caso-cot-const-5426-unit-9600-arrastrado.md`.
Estado: **propuesta, nada aplicado en el CRM.**

## Problema

Cuando el Cotizador (Creator) copia una cotización, actualiza Cantidad y total, pero deja el
campo interno **"Unit"** de cada línea con el valor de la cotización original. Ese valor pasa
también a la Orden de Venta. Ejemplo: 9.600 arrastrado de la 4236 a la 4469, 5067 y 5426.

## Qué valor dejar: la Cantidad, no 0

En todas las cotizaciones sanas "Unit" es **igual a la Cantidad** (revisadas 40 líneas del
10 al 14-12). Ponerlo en 0 sería un valor que hoy no existe en ninguna cotización y, si el ERP
o alguna plantilla lo leen, podría romper algo. Copiar la Cantidad deja el dato como
en cualquier cotización normal.

## Dos caminos (se pueden hacer los dos)

### A) Arreglo de fondo — proveedor del Cotizador
Al clonar/recotizar, el Cotizador puede hacer una de estas dos cosas en cada línea:

1. **Recalcular (recomendado):** enviar `Unit = Quantity` y `Real_Unit = Quantity` con la
   cantidad nueva. Queda igual que cualquier cotización de Construcción/Rental.
2. **Dejar en blanco:** no copiar `Unit` ni `Real_Unit` de la cotización original. Es viable:
   las cotizaciones de Ferretek (COT-FRT) y MAK ya llegan con `Unit` vacío y funcionan. Pero
   antes hay que confirmar con el proveedor que el ERP / la OV no lean `Unit`.

Pregunta clave para el proveedor: **¿para qué usa el Cotizador o la integración con el ERP los
campos `Unit` y `Real_Unit`?** Si no los usa, cualquiera de las dos opciones sirve.

### B) Red de seguridad en el CRM — función + regla de flujo
No depende del proveedor. Corrige cualquier línea donde "Unit" no coincida con la Cantidad.

**Regla de flujo**
- Módulo: Cotizaciones
- Cuándo: al **crear o editar** (cada vez que se guarda). Esto cubre que el Cotizador reemplaza
  las líneas segundos después de crear la cotización.
- Condición: Fase de Cotización **distinta de** Cerrada Ganada / Cerrada Perdida (las cerradas
  quedan bloqueadas).
- Acción: función `SB Igualar Unit a Cantidad` con argumento `quoteId = ${Cotizaciones.Id de cotización}`.

**Función (Deluge)**
```deluge
void automation.SB_Igualar_Unit_a_Cantidad(String quoteId)
{
	quote = zoho.crm.getRecordById("Quotes", quoteId.toLong());
	items = quote.get("Quoted_Items");
	if(items == null || items.size() == 0)
	{
		return;
	}
	hayCambios = false;
	lineas = List();
	for each it in items
	{
		cant = it.get("Quantity");
		if(it.get("Unit") != cant)
		{
			hayCambios = true;
		}
		linea = Map();
		linea.put("id", it.get("id"));
		linea.put("Product_Name", {"id": it.get("Product_Name").get("id")});
		linea.put("Quantity", cant);
		linea.put("List_Price", it.get("List_Price"));
		linea.put("Unit", cant);
		lineas.add(linea);
	}
	// Solo actualiza si alguna línea estaba mal (evita guardar de más)
	if(hayCambios)
	{
		resp = zoho.crm.updateRecord("Quotes", quoteId.toLong(), {"Quoted_Items": lineas});
		info resp;
	}
}
```

Notas:
- Se envían **todas** las líneas con su `id` (si falta una, Zoho la borra). Se mandan también
  producto, cantidad y precio para que la línea no cambie.
- La actualización hecha por la función no vuelve a disparar las reglas de flujo (no hay loop).

## Prueba en Sandbox (antes de Producción)
1. Crear la función y la regla en Sandbox.
2. Clonar desde el Cotizador una cotización con varias líneas y cambiar las cantidades.
3. Verificar en cada línea: Unit = Cantidad; precio, descuento, IVA y total **sin cambios**.
4. Avanzar hasta Cerrada Ganada y revisar que la OV tenga Unit = Cantidad.
5. Revisar que no se dupliquen ni borren líneas, y que el PDF salga igual.

## Datos ya existentes (opcional)
Corregir Unit = Cantidad en cotizaciones abiertas mal cargadas, con OK de Simón. Las cerradas
(como 5426 y su OV) están bloqueadas; corregirlas solo si el ERP usa "Unit".
