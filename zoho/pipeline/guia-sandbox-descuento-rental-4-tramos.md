# Guía Sandbox: aprobación de descuento Rental en 4 tramos (v4, paso a paso)

Versión 4 (17-12-2026). Se arma en el **CRM Sandbox**; no se toca el
Cotizador ni el registro IDFUNC-59. Propuesta base:
`propuesta-rental-aprobacion-descuento-4-tramos.md`.

## Resultado esperado

| Descuento de la cotización | Aprueba y recibe aviso |
|---|---|
| hasta 5% | nadie (lo da el vendedor) |
| más de 5% hasta 10% | Jefe Ventas de la zona (Norte / Centro / Sur) |
| más de 10% hasta 15% | Mauricio Correa |
| más de 15% | rol Gerente Rental (solo Andrés Salah) |

El Cotizador sigue marcando "Aprobación Descuento" cuando hay más de 5%.
El campo nuevo "% Descuento Cotización" decide a quién le toca.

## Estado real en PRODUCCIÓN (capturas de Simón, 15-12-2026)

Proceso "UN Rental - Arriendo" — 6 reglas. Criterios comunes: UN = Rental ·
Fase de Cotización = Pendiente de Aprobación · Aprobación Descuento =
Seleccionado · Tipo de Negocio = Arriendo. Aprobadores son **roles**.

| # | Zona | Superó 15% | Aprobadores |
|---|---|---|---|
| 1 | Sur | Sí | Jefe Ventas Zona Sur → Gerente Rental |
| 2 | Norte | No | Jefe Ventas Zona Norte |
| 3 | Centro | No | Jefe Ventas Zona Centro |
| 4 | Centro | Sí | Jefe Ventas Zona Centro → Gerente Rental |
| 5 | Sur | No | Jefe Ventas Zona Sur |
| 6 | Norte | Sí | Jefe Ventas Zona Norte (Todos) → Gerente Rental |

Acciones: reglas con cadena → "Acción después de cada aprobación": Sub Fase
de Cotización = "Aprobado parcialmente jefe zonal" (1ª) / "Aprobado por
Descuento de Item - 1" (2ª). Todas → aprobación final: función "Ejecución
Proceso de Aprobación descuento item 1"; rechazo: Fase de Cotización =
Cotización Rechazada. Rol Gerente Rental hoy: Andrés Salah y Carlos Moraga.

## Decisiones de Simón (17-12-2026)

- Cada tramo aprueba solo (sin cadena jefe → gerente).
- Las reglas antiguas "superó = Sí" **no se borran**: se neutralizan con la
  condición imposible **% Descuento Cotización < 0** y se mueven al final
  (Zoho no permite desactivar una regla suelta de un proceso de aprobación).
- Tramo >15%: rol **Gerente Rental**; Simón saca a Carlos Moraga del rol.
- "Todos" en la regla Norte: da igual.

## Estado OBJETIVO del proceso

| Orden | Zona | Criterio % | Aprobador | Estado |
|---|---|---|---|---|
| 1 | Norte | % ≤ 10 | rol Jefe Ventas Zona Norte | activa |
| 2 | Centro | % ≤ 10 | rol Jefe Ventas Zona Centro | activa |
| 3 | Sur | % ≤ 10 | rol Jefe Ventas Zona Sur | activa |
| 4 | — | % > 10 y % ≤ 15 | usuario Mauricio Correa | nueva |
| 5 | — | % > 15 | rol Gerente Rental | nueva |
| 6-8 | Norte/Centro/Sur | superó = Sí **y % < 0** | Jefe → Gerente | sin efecto (respaldo) |

---

## PASO 0 — Antes de empezar

1. Confirma que estás en el **Sandbox** (aviso/franja arriba).
2. Saca **captura** de cada regla del proceso "UN Rental - Arriendo" del
   Sandbox y de las reglas de aviso Rental, tal como están hoy.
3. Ten a mano las capturas de Producción (arriba está el resumen): el
   Sandbox debe terminar como el "Estado objetivo".

---

## PASO 1 — Crear el campo "% Descuento Cotización"

1. **Engranaje** (Configuración) → **Personalización** → **Módulos y
   campos** → **Cotizaciones** → pestaña **Diseños** → **Standard**.
2. Arrastra **Fórmula** desde la izquierda a una sección visible (no
   "Ocultar").
3. Etiqueta: `% Descuento Cotización` · Tipo de devolución: `Decimal` ·
   Lugares decimales: `2`.
4. Expresión (inserta los campos con "Insertar campos"):

   `If(${Cotizaciones.Subtotal sin descuento} > 0, ${Cotizaciones.Descuento Total de Productos} / ${Cotizaciones.Subtotal sin descuento} * 100, 0)`

5. **Verificar sintaxis** → debe salir correcta (comas, no punto y coma).
6. Si pregunta qué hacer con campos vacíos: **tratar como 0**.
7. **Guardar** el campo y **Guardar** el diseño.
8. Comprueba en una cotización Rental con descuento (1.000.000 sin
   descuento y 120.000 de descuento → **12,00**). Manda captura.

---

## PASO 2 — Dejar a Carlos Moraga fuera del rol Gerente Rental

1. Configuración → **Usuarios y control** → **Usuarios** → busca
   **Carlos Moraga**.
2. Editar → en **Rol**, elige otro rol (Zoho no permite usuario sin rol;
   define cuál le corresponde).
3. Guardar. Revisa que en el rol **Gerente Rental** quede solo
   **Andrés Salah**.
4. Hazlo en Sandbox ahora y en Producción al final (paso 7).

---

## PASO 3 — Proceso de aprobación "UN Rental - Arriendo"

Ruta: **Configuración → Automatización → Procesos de aprobación** →
Cotizaciones → **UN Rental - Arriendo**.

### 3.1 Las 3 reglas de Jefe Zonal (las de "superó = No seleccionado")

Para cada zona (Norte, Centro, Sur):

1. Abre la regla (lápiz / editar).
2. En la condición **"Rental - superó Porcentaje Descuento — ES — No
   seleccionado"**, cambia el **campo** por **% Descuento Cotización**,
   operador **<=** (menor o igual), valor **10**. Al cambiarla en su lugar,
   el número y el patrón de criterios quedan iguales.
3. Aprobador: rol **Jefe Ventas Zona [la zona]**, "Cualquier".
4. Acciones: deja las de Producción → aprobación final: función
   "Ejecución Proceso de Aprobación descuento item 1"; rechazo: Fase de
   Cotización = Cotización Rechazada.
5. **Guardar**.

Si "% Descuento Cotización" no aparece en la lista de campos: detente y
avísame.

### 3.2 Neutralizar las 3 reglas antiguas de "superó = Seleccionado"

Para cada una (Norte, Centro, Sur):

1. Abre la regla.
2. Botón **+** para agregar una condición nueva:
   **% Descuento Cotización — < (menor que) — 0**.
3. En **Patrón de criterios**, agrega el número nuevo con "y" al final.
   Ejemplo: si era `(1 y ((((2 y 3) y 4) y 5) y 6))` queda
   `(1 y ((((2 y 3) y 4) y 5) y 6)) y 7`.
4. **No toques** aprobadores ni acciones (es el respaldo).
5. **Guardar**.

Para volver atrás algún día: borrar esa condición 7 y reordenar.

### 3.3 Regla nueva: Mauricio Correa (más de 10% hasta 15%)

1. **+ Agregar regla** (o "Agregar otra regla").
2. Criterios:
   1. UN — ES — Rental
   2. Fase de Cotización — ES — Pendiente de Aprobación
   3. Aprobación Descuento — ES — Seleccionado
   4. Tipo de Negocio — ES — Arriendo
   5. % Descuento Cotización — > — 10
   6. % Descuento Cotización — <= — 15

   Patrón: `1 y 2 y 3 y 4 y 5 y 6`. **Sin Zona.**
3. Aprobador: **Usuarios** → **Mauricio Correa**.
4. Acciones: aprobación final → función "Ejecución Proceso de Aprobación
   descuento item 1"; rechazo → Fase de Cotización = Cotización Rechazada.
5. **Guardar**.

### 3.4 Regla nueva: Gerente Rental (más de 15%)

1. **+ Agregar regla**.
2. Criterios: los mismos 1 a 4 de arriba, y
   5. % Descuento Cotización — > — 15

   Patrón: `1 y 2 y 3 y 4 y 5`. **Sin Zona.**
3. Aprobador: **Roles** → **Gerente Rental** → "Cualquier".
4. Acciones: las mismas que en 3.3.
5. **Guardar**.

### 3.5 Orden de las reglas

**Reordenar reglas** y dejar:

1. Jefe Norte (≤10) · 2. Jefe Centro (≤10) · 3. Jefe Sur (≤10) ·
4. Mauricio (10–15) · 5. Gerente Rental (>15) ·
6-8. las 3 antiguas neutralizadas.

**Guardar**. Revisa que el proceso siga **activo**.

---

## PASO 4 — Correos de aviso

Ruta: **Configuración → Automatización → Reglas de flujo de trabajo** →
módulo **Cotizaciones**. Busca las que empiezan con "Notificar … Rental".
Antes de tocar cada una, saca captura.

### 4.1 Avisos a Jefes Zonales (Norte, Centro, Sur)

1. Abre la regla de la zona.
2. Cambia la condición "Rental - superó Porcentaje Descuento — No
   seleccionado" por **% Descuento Cotización <= 10**.
3. Correo: no se toca. **Guardar**.

### 4.2 Aviso al Gerente

1. Abre **"Notificar Gerente Rental"**.
2. Cambia la condición de "superó" por **% Descuento Cotización > 15**.
3. Correo **Para**: Andrés Salah. **Guardar**.

### 4.3 Aviso nuevo a Mauricio Correa

1. Plantilla: Configuración → Personalización → **Plantillas** → **Correo
   electrónico** → **"Aprobación Rental Zona norte"** → **…** → **Clonar** →
   nombre `Aprobación Rental Subgerente` → ajusta el texto → **Guardar**.
2. Regla: en la lista de reglas de flujo, "Notificar jefe zona norte
   Rental" → **…** → **Clonar** → nombre `Notificar Subgerente Rental`.
3. Quita la condición de **Zona**; deja **% > 10** y **% <= 15**.
4. Acción de correo: plantilla "Aprobación Rental Subgerente", **Para**:
   Mauricio Correa.
5. **Guardar** y que quede **activa** (interruptor).

> Si alguna regla de aviso antigua (de la cadena jefe → gerente) ya no se
> usa, **apágala con el interruptor**, no la borres.
>
> En Sandbox puedes poner **tu correo** en "Para" para no avisar a la gente
> real. Vuelve a dejar los reales antes de Producción.

---

## PASO 5 — Pruebas (desde el Cotizador del Sandbox)

Cotizaciones Rental (Arriendo), mismo descuento en todas las líneas:

| Caso | Descuento | Zona | Debe pasar |
|---|---|---|---|
| 1 | 4% | cualquiera | no pide aprobación |
| 2 | 8% | Norte | Jefe Zona Norte |
| 3 | 10% | Centro | Jefe Zona Centro |
| 4 | 12% | Sur | Mauricio Correa |
| 5 | 15% | cualquiera | Mauricio Correa |
| 6 | 18% | cualquiera | Gerente Rental (Andrés), sin pasar por el jefe |

En cada una: mira **% Descuento Cotización**, y en **Cronología** el
"Enviado para aprobación", el aprobador y el correo. Aprueba una y rechaza
otra y revisa la Fase. Manda resultados o capturas.

---

## PASO 6 — Si algo sale mal

- Regla de jefe: volver a poner "superó = No seleccionado" en vez de % ≤ 10.
- Reglas antiguas: borrar la condición "% < 0" y reordenar.
- Reglas nuevas (Mauricio, Gerente): agregarles "% < 0" o borrarlas.
- Avisos: apagar con el interruptor los nuevos y restaurar condiciones.

## PASO 7 — Producción (con todo OK en Sandbox)

1. Correos reales en "Para".
2. Paso 1 (campo), paso 2 (Carlos Moraga), pasos 3 y 4 en Producción
   (o despliegue desde Sandbox).
3. Comentario de IDFUNC-59: "0-5% vendedor · 6-10% Jefe Zonal · 11-15%
   Mauricio Correa · 16%+ Gerente Rental".
4. Avisar para dejarlo anotado como implementado.
