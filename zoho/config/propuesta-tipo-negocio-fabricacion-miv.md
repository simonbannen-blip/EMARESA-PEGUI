# Propuesta: Tipo de Negocio "Fabricación" dentro de MIV (Inamar Vapor) + genéricos

Pedido 2026-12-10. Alternativa a crear una UN nueva (ver `plan-nueva-un-clon-miv.md`):
en vez de otra UN, sumar un **Tipo de Negocio "Fabricación"** a MIV con productos genéricos propios.

## Cómo está armado hoy (relevado en Producción)

- **Tipo de Negocio** en Oportunidades/Cotizaciones/OV = campo `L_nea`, lookup al módulo
  **Tipos de Negocio por UN** (`L_neas_porUN`). Ese módulo es simple: solo **Nombre + UN**.
- MIV ya tiene 4 Tipos de Negocio: Vapor Proyecto Equipos y Calderería, Vapor Proyecto Equipos
  Procesos, Vapor GLP, Vapor Proyecto Izaje.
- El lookup en Oportunidades filtra "UN del Tipo de Negocio = UN de la Oportunidad", y el
  Client Script de Oportunidades **ya muestra** el campo para Inamar Vapor.
  → Un Tipo de Negocio nuevo con UN = Inamar Vapor aparece solo, sin tocar nada más.
- **Productos genéricos**: ya existe el patrón en otras UN (un producto con precio 1 que el
  vendedor usa y le cambia descripción/precio en la línea):
  `88888888 Inamar Izaje - Producto genérico`, `77777777 Geosintéticos - Producto Genérico`,
  `777777777 Rental - Producto Genérico Subarriendo`, `9999999 Maquinaria - Producto Genérico`.
- **Hoy los productos se relacionan con la UN, no con el Tipo de Negocio** (Productos ↔ UN).
  No existe un vínculo Producto ↔ Tipo de Negocio.

## Propuesta

1. **Tipo de Negocio**: crear registro "Vapor Fabricación" (o el nombre que definan),
   UN = Inamar Vapor. *(1 registro, lo puedo crear yo con OK.)*
2. **Genéricos de Fabricación**: crear N productos genéricos (ej. "MIV Fabricación - Genérico
   Calderería", "… - Genérico Estructuras", etc.), con código propio, precio 1, y
   relacionarlos a la UN Inamar Vapor. *(Los puedo crear yo con OK, una vez definida la lista.)*
   Como Fabricación **no pasa por el ERP** (todo nativo CRM, confirmado por Simón 2026-12-10),
   los códigos son libres — usar un prefijo propio (ej. `FAB-001`) que no choque con códigos ERP.
3. **"Relacionados" con Fabricación** — dos niveles, a elegir:
   - **A. Simple (recomendado para partir)**: los genéricos se identifican por el nombre
     ("MIV Fabricación - …"). El vendedor los busca escribiendo "Fabricación". Sin configuración extra.
   - **B. Amarrado**: nuevo campo en Productos "Tipo de Negocio" (lookup a Tipos de Negocio por UN)
     + validación (función o client script en Cotizaciones) que avise si la cotización es de
     Fabricación y usa productos que no son de Fabricación, o viceversa. Más trabajo y mantención.
4. **Ajustes que suelen colgar del Tipo de Negocio** (revisar en Sandbox): vistas/informes
   por Tipo de Negocio, reglas de aprobación o flujos que filtren por `L_nea`, plantilla PDF si
   Fabricación lleva condiciones distintas.

## ⚠️ Cortar el envío al ERP para Fabricación

Hoy, en el Plan de acción de **Cotizaciones**, la transición **"Confirmar la Cotización"**
(→ Cerrada Ganada) ejecuta la función **"Crear Orden de Venta"**, que crea la OV y la manda al ERP.
Si una cotización de MIV-Fabricación pasa por ahí, **se enviaría al ERP** con productos que el ERP
no conoce → error / OV rechazada.

Qué hacer (en Sandbox primero):
1. En "Confirmar la Cotización", agregar al criterio: **Tipo de Negocio ≠ Vapor Fabricación**.
2. Para Fabricación, usar una transición de cierre **sin envío al ERP** — mismo patrón que
   "Ganada por B2b" (armada en Sandbox 2026-07-30: mismo origen/destino, sin la función
   "Crear Orden de Venta"), con criterio **Tipo de Negocio = Vapor Fabricación**.
3. Si quieren igual una **OV dentro del CRM** (sin ERP): crearla con "Convertir a OV" nativo
   o una función que cree la OV sin la llamada al ERP. Definir si hace falta.
4. Revisar en Oportunidades/Cotizaciones cualquier otro flujo o botón que llame al ERP
   (ej. "Enviar diferencia por Expedido") y excluir Fabricación igual.

## Esfuerzo

| Opción | Tiempo |
|---|---|
| Tipo de Negocio + genéricos (A) + cortar envío ERP | ~1 día en Sandbox + medio día en Producción |
| Con vínculo y validación (B) | +1–2 días |
| vs. UN nueva clon de MIV | ~3–4 días + proveedor ERP |

## Pendiente de Simón
- Nombre exacto del Tipo de Negocio.
- Lista de genéricos (nombre; código interno libre).
- ¿Fabricación necesita OV dentro del CRM al ganar, o basta con Cerrada Ganada?
- Opción A o B.
