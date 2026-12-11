# Checklist de pruebas en Sandbox — Tipo de Negocio "Fabricación" (MIV)

Fecha: 2026-12-11. Contexto y configuración: `zoho/config/propuesta-tipo-negocio-fabricacion-miv.md`.

Preparación:
- Probar idealmente con un usuario de perfil **Vendedor MIV** (y si se puede, también
  **Responsable de Área MIV y MAK**). Si solo se puede como Administrador, anotarlo: el
  administrador ve todo y puede esconder problemas de permisos.
- Usar un cliente de prueba (no uno real).

| # | Qué probar | Cómo | Resultado esperado | OK? |
|---|---|---|---|---|
| 1 | Aparece el Tipo de Negocio | Crear Oportunidad, UN = Inamar Vapor, abrir "Tipo de Negocio" | Sale **Fabricación** junto a los 4 de MIV | |
| 2 | No se cuela en otra UN | Crear Oportunidad con otra UN (ej. Inamar Izaje) y abrir "Tipo de Negocio" | **No** sale Fabricación | |
| 3 | Guardar la Oportunidad | Volver a la de MIV, elegir Fabricación, guardar | Guarda sin error y queda con Tipo de Negocio = Fabricación | |
| 4 | Generar cotización | En la Oportunidad, usar el botón/transición con que MIV genera cotización | Se crea la Cotización ligada a la Oportunidad | |
| 5 | Tipo de Negocio en la cotización | Abrir la Cotización | Tipo de Negocio = Fabricación (si sale vacío, anotarlo: hay que ver si se copia) | |
| 6 | Encontrar los genéricos | En las líneas, buscar "Genérico Fabricación" | Salen los **5** genéricos | |
| 7 | Editar la línea | Poner un genérico, cambiar descripción, cantidad y precio | Guarda y respeta descripción y precio | |
| 8 | Totales e IVA | Revisar Subtotal, IVA y Total en la cotización | Montos correctos, IVA 19% calculado | |
| 9 | PDF | Generar el PDF de cotización de MIV (con el usuario vendedor) | Sale el nombre/descripción del genérico, precio, IVA y total (IVA **no** en blanco) | |
| 10 | Enviar | Pasar la cotización a **Enviada** como lo hace MIV hoy | Pasa sin error | |
| 11 | Clonar cotización | Clonar la cotización (como hace MIV) | Se clona con las líneas de genéricos | |
| 12 | Ganar | En la Oportunidad, **Ganar Oportunidad** | Oportunidad queda **Cerrada Ganada** sin error | |
| 13 | Sin Orden de Venta | Revisar la lista relacionada "Órdenes de venta" de la Oportunidad y de la Cotización | **No** se creó ninguna OV | |
| 14 | Perder (otra oportunidad) | Crear otra Oportunidad de Fabricación y usar **Perder Oportunidad** | Pide Motivo de Pérdida y queda Cerrada Perdida | |
| 15 | Informes / vistas | Filtrar Oportunidades por Tipo de Negocio = Fabricación | Aparecen las de prueba | |

Si algo falla: anotar número de prueba, nombre de la Oportunidad/Cotización y captura del error.

## Después de las pruebas
1. Borrar o marcar las Oportunidades/Cotizaciones de prueba.
2. Pasar a Producción: crear el Tipo de Negocio "Fabricación" (UN Inamar Vapor) y los 5 genéricos
   con la misma ficha. Repetir rápido las pruebas 1, 6, 9 y 12 en Producción con un caso real o de prueba.
