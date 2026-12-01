# Guía Sandbox: nueva Fase de Cotización "Actualización de oferta" (solo Inamar Vapor)

**Fecha:** 2026-10-23 · **Estado:** propuesta, pendiente de probar en Sandbox
y del OK de Simón para pasar a Producción.

## Pedido
Nueva fase de Cotización **"Actualización de oferta"**:
- disponible **solo para la UN Inamar Vapor**;
- seleccionable desde **todas las fases menos Cerrada Ganada y Cerrada Perdida**.

## Lo revisado en Producción (solo lectura)
- Cotizaciones tiene **un solo diseño** ("Standard"), compartido por todas
  las UN. La UN es un campo de búsqueda (`UN`), no un diseño propio.
- Por eso **no se puede ocultar el valor del listado por UN** con diseños:
  el valor nuevo de "Fase de Cotización" existe para todos. Lo que lo
  restringe a Inamar Vapor es el **Blueprint**: la fase la mueve el
  Blueprint "SB Gestión de Cotizaciones" (el vendedor no la edita a mano),
  así que si la transición tiene criterio **UN = Inamar Vapor**, solo esas
  cotizaciones ven el botón.
- Valores actuales de Fase de Cotización: Creada, Pendiente de Aprobación,
  Solicitud de Equipo, Cotizacion Parcialmente Aprobada, Cotización
  Aprobada, Cotización Rechazada, Enviada, Cerrada Ganada, Cerrada Perdida,
  Ganada, Pendiente de revisión, Sin Stock suficiente, Lista para
  Confirmar, Lista para Clonar, Direc. de Facturación/Despacho validada,
  Recotizada, En proceso de recotización.
- Cotizaciones de Inamar Vapor hoy: Enviada 139, Creada 50, Cerrada
  Perdida 7 (usan básicamente Creada → Enviada → Cierre).

## Diseño propuesto
1. Nuevo valor **"Actualización de oferta"** en el campo Fase de Cotización.
2. En el Blueprint, una **transición común** llamada "Actualización de
   oferta" (destino: Actualización de oferta), disponible desde todas las
   fases del Blueprint **excepto** Cerrada Ganada y Cerrada Perdida, con
   criterio **UN = Inamar Vapor**.
3. Desde "Actualización de oferta" la cotización tiene que poder seguir:
   transiciones de salida hacia **Enviada** (volver a enviar la oferta
   actualizada), **Cerrada Ganada** y **Cerrada Perdida**. *(A confirmar
   por Simón: si debe salir a otras fases.)*

---

## Paso a paso en Sandbox

### Parte 0 — Preparar el Sandbox
1. **Configuración → Espacio de desarrollador → Sandbox → Abrir Sandbox.**
   Si el sandbox es antiguo, conviene **refrescarlo** (Actualizar desde
   Producción) para que tenga la versión actual del Blueprint
   "SB Gestión de Cotizaciones".
2. Revisar que en el Sandbox exista el registro **Inamar Vapor** en
   Unidades de Negocio y al menos una cotización de prueba con UN =
   Inamar Vapor (si no, créala a mano).
3. Desactivar en Sandbox las reglas de Cotizaciones que mandan datos a
   Creator/ERP (ej. "Enviar Sub Fase de Cotizacion a Creator"), para que
   las pruebas no lleguen a sistemas reales.

### Parte 1 — Agregar el valor al campo
1. **Configuración → Personalización → Módulos y campos → Cotizaciones →
   Diseño Standard.**
2. Buscar el campo **Fase de Cotización** → engranaje → **Editar
   propiedades**.
3. Agregar el valor **Actualización de oferta** (ubicarlo después de
   "Enviada" para que quede ordenado).
4. **Guardar** y luego **Guardar diseño**.

> Ojo: el valor queda visible para todas las UN en filtros y vistas, pero
> nadie podrá llegar a él salvo por la transición del Blueprint.

### Parte 2 — Agregar la fase y la transición al Blueprint
1. **Configuración → Automatización → Blueprint →** abrir
   **"SB Gestión de Cotizaciones"** → **Editar**.
2. En el panel izquierdo (Fases), arrastrar **Actualización de oferta** al
   lienzo.
3. Crear la **transición común**: en el lienzo, botón **"+ Transición
   común"** (Common Transition).
   - Nombre: `Actualización de oferta`
   - **Desde:** marcar todas las fases **menos Cerrada Ganada y Cerrada
     Perdida** (y menos la propia "Actualización de oferta").
   - **Hasta:** Actualización de oferta.
4. Abrir la transición nueva → pestaña **Antes**:
   - **Quién:** los mismos que tienen hoy las demás transiciones (ej.
     Propietario del registro + los roles de Inamar Vapor que la usan).
   - **Criterios:** `UN` **es** `Inamar Vapor`. Esto es lo que hace que
     solo aparezca en cotizaciones de Inamar Vapor.
5. Pestaña **Durante** (opcional, recomendado): pedir una **Nota** o un
   campo obligatorio con el motivo de la actualización, para dejar
   registro de qué cambió en la oferta.
6. Pestaña **Después** (opcional): alerta o tarea si se quiere avisar a
   alguien.
7. Crear las **transiciones de salida** desde "Actualización de oferta":
   arrastrar desde la fase nueva hacia **Enviada** (ej. "Confirmar Envío
   de Cotización Actualizada"), **Cerrada Ganada** y **Cerrada Perdida**,
   copiando la configuración (Quién/Durante/Después) de las transiciones
   equivalentes que ya existen, para no perder validaciones ni funciones
   (ej. la creación de OV al ganar).
8. **Guardar** y **Publicar**.

> Si en vez de "Transición común" el Blueprint tiene **fases paralelas o
> un Blueprint distinto por UN**, la idea es la misma: la transición común
> va en el Blueprint que cubre a Inamar Vapor, con el criterio de UN.

### Parte 3 — Probar en Sandbox
| Prueba | Resultado esperado |
|---|---|
| Cotización Inamar Vapor en Creada | Aparece botón "Actualización de oferta" |
| Cotización Inamar Vapor en Enviada | Aparece botón "Actualización de oferta" |
| Cotización Inamar Vapor en Cerrada Ganada / Perdida | **No** aparece |
| Cotización de otra UN (ej. Inamar Izaje) en Enviada | **No** aparece |
| Ejecutar la transición | Fase queda en "Actualización de oferta" |
| Desde "Actualización de oferta" | Se puede pasar a Enviada / Cerrada Ganada / Cerrada Perdida |
| Revisar Oportunidad asociada | La regla "SB Actualizar Fase de Oportunidad según Cotización" no la mueve mal |

### Parte 4 — Antes de pasar a Producción (revisar)
- **Creator / Cotizador:** la regla "Enviar Sub Fase de Cotizacion a
  Creator" manda la fase al Cotizador. Confirmar con el proveedor que
  Creator acepte el valor nuevo "Actualización de oferta" (si valida
  contra una lista, puede rechazarlo).
- **Regla "SB Actualizar Fase de Oportunidad según Cotización":** decidir
  si la Oportunidad debe cambiar de fase cuando la Cotización pasa a
  "Actualización de oferta" (por defecto no se toca).
- **Informes / vistas** que filtren por Fase de Cotización: agregar el
  valor nuevo si corresponde.

### Parte 5 — Pasar a Producción
Repetir Parte 1 y Parte 2 en Producción (o usar **Implementar cambios**
desde el Sandbox, si el Blueprint aparece en la lista de cambios), y
hacer una prueba con una cotización real de Inamar Vapor.

## Pendiente
- Confirmar transiciones de salida desde "Actualización de oferta".
- Confirmar con proveedor el impacto en Creator.
- OK de Simón para aplicar en Producción.

## Avance 2026-10-26 (Sandbox)
- Simón ya agregó la fase "Actualización de oferta" al lienzo del
  Blueprint (sin transiciones aún). El Blueprint ya usa transiciones
  comunes (marca "C"): "Confirmar Envío de Cotización" → Enviada,
  "Perder Cotización" → Cerrada Perdida, "Transición 1", "Marcar Sin Stock".
- Siguiente paso indicado:
  1. Transición común nueva hacia "Actualización de oferta" (desde todas
     las fases menos Cerrada Ganada/Perdida), criterio UN = Inamar Vapor.
  2. Para las salidas, **reusar** las transiciones comunes existentes:
     agregar "Actualización de oferta" como fase de origen en
     "Confirmar Envío de Cotización" (→ Enviada) y "Perder Cotización"
     (→ Cerrada Perdida). Desde Enviada sigue el flujo normal a Ganada.
  3. Límite de tiempo de la fase: dejar vacío.
  4. Pendiente de Simón: si fases de post-venta (Lista para Confirmar,
     Direc. de Facturación/Despacho, pendiente aprobación despacho) deben
     quedar fuera del "Desde".
- En el "Durante" de la transición no aparece "Notas" como campo. Se
  indicó crear en Cotizaciones un campo Área de texto
  **"Motivo actualización de oferta"** y pedirlo obligatorio en el
  Durante. (Campos multilínea existentes revisados — Detalle Revisión,
  Comentario del Motivo de Pérdida, etc. — ya tienen otro uso.)
  Al pasar a Producción, crear el mismo campo antes del Blueprint.

## Cambio de diseño 2026-10-26: nota manual + permitir clonar
- Simón descarta el campo de motivo: los vendedores dejarán una **nota
  manual** al pasar a "Actualización de oferta".
- Nuevo objetivo: **cuando la cotización está en "Actualización de
  oferta", se debe poder clonar** (hoy el Client Script "Deshabilitar
  clonar cotización" — Cotizaciones · página Clonar · onSave — solo deja
  clonar a ciertos perfiles; ver
  `zoho/config/caso-usuarios-miv-no-pueden-clonar-cotizaciones.md`).
- Script propuesto (reemplaza al actual, probar primero en Sandbox):

```js
var user = ZDK.Apps.CRM.Users.fetchById($Crm.user.id);
var fase = ZDK.Page.getField('Quote_Stage').getValue();
log('Perfil: ' + user.profile.name + ' | Fase al clonar: ' + fase);

// Perfiles que siempre pueden clonar cotizaciones
var perfilesPermitidos = [
    'Administrator',
    'Responsable de Área MIV y MAK',
    'Vendedor MIV'
];

// Cotizaciones en "Actualización de oferta" (solo Inamar Vapor llega a
// esa fase) se pueden clonar con cualquier perfil. La copia parte en Creada.
if (fase === 'Actualización de oferta') {
    ZDK.Page.getField('Quote_Stage').setValue('Creada');
    return true;
}

if (perfilesPermitidos.indexOf(user.profile.name) === -1) {
    ZDK.Client.showAlert('Hola ' + user.first_name + ' ' + user.last_name + ', usted no tiene permisos para clonar cotización!');
    return false;
}
```

- Supuesto a validar en Sandbox: que la pantalla de clonar traiga la Fase
  de la cotización original. Si al clonar sale el bloqueo igual, la
  pantalla trae otra fase (ej. Creada) y hay que leer la fase desde la
  cotización original.
- Pendiente: qué pasa con la cotización original después de clonar
  (¿queda en Actualización de oferta, pasa a Recotizada o Cerrada
  Perdida?).
- Confirmado por Simón (26-10): se clona con el **Clonar normal** ("…" →
  Clonar) y la **original queda en "Actualización de oferta"** (no se
  mueve). El script propuesto cubre ese caso tal cual; no hace falta
  tocar el botón personalizado "Clonar Cotización".

## Prueba Sandbox 2026-10-26: la copia queda en "Actualización de oferta"
- Con el script, al clonar la copia sigue en "Actualización de oferta":
  el `setValue('Creada')` del Client Script no se aplica (probable: el
  Blueprint controla el campo Fase en el formulario).
- Plan B entregado: **regla de flujo de trabajo** en Cotizaciones,
  al **Crear**, condición Fase de Cotización = Actualización de oferta
  (solo una clonada se crea en esa fase), acción:
  - Opción 1: Actualización de campo Fase de Cotización = Creada.
  - Opción 2 (si Fase no aparece en Actualización de campo por el
    Blueprint): función Deluge:

```deluge
void automation.clonadaAFaseCreada(Int cotId)
{
	datos = Map();
	datos.put("Quote_Stage","Creada");
	respuesta = zoho.crm.updateRecord("Quotes",cotId,datos);
	info respuesta;
}
```
    Argumento `cotId` = Cotizaciones → ID de Cotizaciones.
- El script de clonar se mantiene (sigue dando el permiso de clonar en
  esa fase); la línea setValue queda sin efecto pero no molesta.

## Extensión 2026-11-02: misma fase en Oportunidades
Pedido de Simón: que "Actualización de oferta" también exista en
Oportunidades (Inamar Vapor).

Revisado en Producción (solo lectura):
- Oportunidades: un diseño (Standard) y un pipeline (Standard). Fase
  (`Stage`) hoy: Creada 0%, Necesita Análisis 20%, Cotización Enviada 75%,
  Negociación 90%, Cerrada Ganada 100%, Cerrada Perdida 0%, Declinada 0%,
  Contactado 0%.
- Blueprint "Gestión de Oportunidades": Creada → Necesita Análisis →
  Cotización Enviada → Negociación → Cerrada Ganada / Cerrada Perdida /
  Declinada. Ya tiene transiciones comunes con criterio de UN (ej. "Ganar
  Oportunidad Ferretek") y "Declinar Oportunidad" desde todas las fases.
- Oportunidades Inamar Vapor: Cotización Enviada 96, Cerrada Perdida 57,
  Cerrada Ganada 31, Declinada 28, Creada 20, Negociación 16.

Pasos en Sandbox:
1. Fase: Configuración → Módulos y campos → Oportunidades → Standard →
   campo Fase → agregar "Actualización de oferta", probabilidad **75%**
   (igual que Cotización Enviada), categoría de previsión **Pipeline /
   Abierto**. Pipeline Standard: agregarla después de Cotización Enviada.
2. Blueprint "Gestión de Oportunidades": arrastrar la fase; transición
   común "Actualización de oferta" desde todas menos Cerrada Ganada,
   Cerrada Perdida y Declinada; Antes → Criterios: UN es Inamar Vapor;
   Quién igual que "Ganar Oportunidad Ferretek".
3. Salidas: transiciones normales desde "Actualización de oferta" hacia
   Cotización Enviada y Negociación (luego sigue el flujo normal).
   "Declinar Oportunidad" ya es común y la cubre. Para perder directo
   desde ahí, crear transición a Cerrada Perdida copiando los campos
   obligatorios de "Perder Oportunidad".
4. Publicar y probar (Inamar Vapor sí ve el botón, otra UN no).

Pendiente de Simón: ¿la Oportunidad se mueve **sola** cuando la
Cotización pasa a "Actualización de oferta" (agregar a la lógica de "SB
Actualizar Fase de Oportunidad según Cotización") o solo a mano?

## 2026-12-01: volver la Oportunidad a "Cotización Enviada" al enviar la clonada
Pedido: con la Oportunidad en "Actualización de oferta", al clonar la
cotización original y **enviar la clonada**, la Oportunidad debe volver a
"Cotización Enviada".

- Ya debería pasar solo: la clonada conserva la misma Oportunidad, y al
  ejecutar "Confirmar Envío de Cotización" (→ Enviada) corre la regla de
  Cotizaciones **"SB Actualizar Fase de Oportunidad según Cotización"**
  (actualización de campo "Act. Fase a Cotización enviada"), que pone la
  Oportunidad en Cotización Enviada.
- Probar en Sandbox: Oportunidad en Actualización de oferta → clonar →
  clonada Creada → Confirmar Envío → Oportunidad debe quedar en
  Cotización Enviada.
- Si no se mueve, revisar en la regla: que la condición sea solo
  "Fase de Cotización = Enviada" (sin exigir una fase previa de la
  Oportunidad) y que esté marcado "repetir cada vez que se edite".
- Complemento opcional (pendiente decisión de Simón): que la Oportunidad
  pase sola a "Actualización de oferta" cuando la Cotización entra en esa
  fase → en el Blueprint de Cotizaciones, transición "Actualización de
  oferta", pestaña Después → Actualización de campo sobre Oportunidades:
  Fase = Actualización de oferta.

## 2026-12-01: guion de prueba completa en Sandbox (entregado a Simón)
0. Preparar: Oportunidad Inamar Vapor de prueba con una Cotización en
   Enviada (Oportunidad en Cotización Enviada); ventana Ctrl+F5.
1. Cotización original → transición "Actualización de oferta" + nota.
   Esperado: Cotización en Actualización de oferta.
2. Oportunidad → transición "Actualización de oferta" (a mano).
   Esperado: Oportunidad en Actualización de oferta.
3. Original → "…" → Clonar → Guardar. Esperado: copia en Creada (regla
   "Clonada actualizacion oferta a creada"), misma Oportunidad; original
   sigue en Actualización de oferta.
4. Copia → "Confirmar Envío de Cotización". Esperado: copia Enviada y
   Oportunidad vuelve a Cotización Enviada.
5. Controles: otra UN no ve los botones; Cerrada Ganada/Perdida no los
   muestran; clonar una cotización en Enviada (sin Administrator en la
   lista) bloquea.
Si un paso falla: pantallazo + Cronología (historial) del registro.

## 2026-12-01: resultado prueba paso 1
- Al poner la original en "Actualización de oferta", la Oportunidad
  sigue en Cotización Enviada → esperado, no había automatización (el
  guion lo hacía a mano en el paso 2). Simón quiere que sea automático.
- Indicado: regla de flujo en **Cotizaciones** (mismo mecanismo que "SB
  Actualizar Fase de Oportunidad según Cotización"):
  - Nombre: "SB Oportunidad a Actualización de oferta".
  - Cuándo: Editar, al modificar el campo Fase de Cotización (o editar
    general + "repetir" si Fase no aparece).
  - Condición: Fase de Cotización = Actualización de oferta.
  - Acción: Actualización de campo → módulo **Oportunidades** (vía
    búsqueda de la cotización) → Fase = Actualización de oferta.
- Con esto el paso 2 del guion pasa a ser automático.
