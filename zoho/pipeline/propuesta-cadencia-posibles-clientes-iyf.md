# Propuesta: Cadencias internas para Posibles clientes de Industria y Ferretería (IyF)

Fecha: 2026-12-02 · Estado: **PROPUESTO — pendiente OK de Simón** (no se tocó el CRM)
Contexto general de cadencias: `guia-cadencias-zoho-crm.md`.

**Decisión de Simón (02-12):** la cadencia **avisa a los usuarios
(vendedores), no a los clientes**. → Solo se usan pasos de **Tarea** y
**Llamada**, que quedan asignados al propietario del Posible cliente (le
llegan como recordatorio/notificación). **Sin pasos de correo al cliente.**

## Lo que muestran los datos (consulta solo lectura, 02-12-2026)

Posibles clientes con UN = Industria y Ferretería (id 5404724000032587507):

| Estado | Total | Creados desde 01-09-2026 |
|---|---:|---:|
| Cotización Enviada | 539 | 480 |
| Estado Inicial | 131 | 123 |
| No Contactado | 7 | 7 |
| Intento de Contacto / Pre-Calificado / Contactado | 8 | 7 |

- **Origen**: todos llegan de la web (WooCommerce **Krafter** y **Luster**),
  creados por el usuario de integración "Emaresa". Unos **200 por mes**.
- **Asignación**: Simón confirma que hay un **flujo que asigna los
  posibles clientes a los usuarios**, que luego los trabajan. (No es una
  "Regla de asignación" de Zoho — la única en Leads es la de Inamar Vapor —
  así que es una regla de flujo/función.) En noviembre: usuario
  **"Maktotal"** (Asistente Ecommerce) recibió ~137 leads IyF (108 ya en
  Cotización Enviada), y el resto se reparte entre Torres, Castillo,
  Cartagena, Lagos, Garcia, Villalobos, Vergara. Unos pocos quedan con
  propietario "Emaresa" (usuario de integración, sin asignar).
- **La cadencia se monta encima de esa asignación**: las tareas van al
  propietario del lead, o sea, al usuario que el flujo ya asignó.
- Hay **duplicados** (misma persona envía el formulario 2 veces el mismo
  día) → generarían tareas dobles.
- Como no hay correos al cliente, el permiso de info comercial (~47 % no
  autoriza) **no afecta**.

## Por qué cadencia y no regla de flujo

Una regla también puede crear tareas, pero la cadencia:
- encadena los pasos (día 0, 1, 3…) en una sola configuración,
- **se detiene sola** cuando el vendedor cambia el Estado (el lead sale
  de la vista) — las tareas siguientes ya no se crean,
- muestra estadística de cuántos leads siguen inscritos/pendientes.

## Diseño propuesto

### Cadencia 1 — "IyF · Primer contacto web" (Estado Inicial)

**Vista de origen** `CAD IyF - Estado Inicial`: UN = Industria y
Ferretería **Y** Estado = Estado Inicial **Y** Propietario ≠ Emaresa
(así solo entran leads **ya asignados** por el flujo; si se inscribieran
antes, la primera tarea le llegaría al usuario de integración) **Y** Hora
de creación ≥ fecha de activación.

| Cuándo | Tipo (al propietario) | Texto |
|---|---|---|
| Día 0 (al entrar) | Tarea, prioridad Alta | "Nuevo lead web: contactar hoy" |
| Día 1 | Llamada | "Llamar al posible cliente" |
| Día 3 | Tarea | "2° intento de contacto — actualiza el Estado" |
| Día 5 | Tarea | "Definir: cotizar, contactar en el futuro o descartar" |

**Termina** cuando el vendedor cambia el Estado o convierte el lead.

### Cadencia 2 (opcional, después) — "IyF · Seguimiento cotización web"

**Vista**: UN = IyF **Y** Estado = Cotización Enviada **Y** no convertido
**Y** Hora de creación ≥ fecha de activación.

| Cuándo | Tipo (al propietario) | Texto |
|---|---|---|
| Día 3 | Llamada | "Seguimiento de la cotización enviada" |
| Día 7 | Tarea | "2° seguimiento de cotización" |
| Día 12 | Tarea | "Cerrar: convertir o marcar perdido" |

## Escalamiento al jefe (opcional)

La cadencia solo asigna al propietario. Si se quiere avisar al jefe de
IyF cuando un lead sigue en Estado Inicial después de X días, eso se hace
con una **regla de flujo** aparte (basada en fecha, Hora de creación + 5
días, condición Estado = Estado Inicial → alerta de correo al jefe).

## Decisiones pendientes (Simón)

1. ¿Partimos solo con la Cadencia 1? (recomendado: ~4 leads/día).
2. ¿El usuario "Maktotal" (Asistente Ecommerce) también debe recibir las
   tareas? Hoy es quien más leads IyF recibe del flujo de asignación.
3. ¿Se agrega el escalamiento al jefe? ¿Quién es y a los cuántos días?
4. Días/plazos de la tabla: ¿te sirven así?

## Pasos en Sandbox (cuando haya OK)

1. Posibles clientes → crear vista `CAD IyF - Estado Inicial` con los
   criterios de arriba.
2. Configuración → Automatización → Cadencias → Crear cadencia →
   módulo Posibles clientes → origen: la vista.
3. Agregar seguimientos: Tarea (día 0), Llamada (día 1), Tarea (día 3),
   Tarea (día 5), cada uno asignado al propietario del registro.
4. Horario: días hábiles, 9:00. Guardar y activar.
5. Probar con 2 leads de prueba IyF: uno se deja en Estado Inicial (deben
   aparecer las 4 tareas en sus días) y a otro se le cambia el Estado tras
   la primera tarea (no deben llegar más).
