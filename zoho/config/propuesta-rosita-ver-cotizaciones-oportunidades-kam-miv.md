# Propuesta: Rosita Zamora ve las Cotizaciones y Oportunidades de Lorena Argomedo y Braulio Guzmán

Fecha: 2026-12-15 · Estado: **propuesta definitiva (ver sección "Alcance confirmado"), la aplica Simón desde Configuración**
(el MCP de Zoho no permite crear reglas de uso compartido; no se tocó el CRM)

## Pedido
Que Rosita pueda ver las cotizaciones y oportunidades de Lorena Argomedo y
Braulio Guzmán.

## Situación actual (datos reales del CRM, Producción)
- **Rosita Zamora** (id 5404724000631668001) · perfil Vendedor MIV · rol
  **Cubicador** (id 5404724000038777559). Es la única usuaria activa con ese rol.
- **Lorena Argomedo** (id 5404724000038062001) y **Braulio Guzmán**
  (id 5404724000038063001) · perfil Vendedor MIV · rol **KAM**.
- Las oportunidades "de" Lorena y Braulio **no están a su nombre**: son de
  presupuesto (Ancao, Herrera, Lledo, Alarcon) y a ellos se les marca en el
  campo **KAM Asociado**:

  | KAM Asociado | Oportunidades | Dueños |
  |---|---|---|
  | Lorena Argomedo | 125 | Ancao 89, Herrera 20, Lledo 14, Argomedo 1, Alarcon 1 |
  | Braulio Guzmán | 109 | Ancao 55, Herrera 40, Lledo 14 |

- Cotizaciones de esas oportunidades: ~187, todas de Ancao (83), Herrera (41),
  Alarcon (38) y Lledo (25). Lorena tiene 1 cotización propia; Braulio 0.
- **Cotizaciones no tiene campo KAM** (el KAM solo existe en Oportunidades).
- Ya existe en Cotizaciones la regla **"R:PMEV a R:Cubicador"** (rol de Lledo →
  Cubicador, lectura/escritura). Por eso hoy Rosita ve solo las de Lledo.

## Propuesta

Configuración → Seguridad → Uso compartido de datos → Reglas de uso compartido.

### 1. Oportunidades — exacta, por KAM Asociado
- Módulo: **Oportunidades** → Nueva regla → tipo **basada en criterios**
- Nombre: `N:KAM Lorena-Braulio a R:Cubicador`
- Criterio: **KAM Asociado** *es* Lorena Argomedo, Braulio Guzmán
- Compartir con: **Roles → Cubicador**
- Acceso: **Solo lectura** (o Lectura/escritura si Rosita debe editarlas)
- Resultado: ve exactamente las 234 oportunidades de ambos KAM.

### 2. Cotizaciones — por rol del equipo de presupuesto (recomendado)
Como Cotizaciones no tiene KAM, se comparte por el dueño:
- Módulo: **Cotizaciones** → Nueva regla → tipo **basada en propietario**
- Registros de: **Roles → Jefe de Presupuesto - Product Manager Equipos y
  Calderería Vapor** (Ancao, Alarcon) → Compartir con **Roles → Cubicador**
- Otra regla igual desde **Roles → Ingeniero de Presupuesto** (Herrera) →
  **Cubicador**
- (Lledo ya está cubierto por la regla existente "R:PMEV a R:Cubicador")
- Acceso: igual que en la regla de Oportunidades.
- Resultado: ve las ~187 cotizaciones de Lorena y Braulio, **más ~46** de esos
  mismos dueños que son de otras oportunidades MIV (sin KAM o de otro KAM).

### 2-bis. Cotizaciones — alternativa exacta (más trabajo)
Crear en Cotizaciones un campo usuario **KAM Asociado**, llenarlo con una
regla de flujo desde la Oportunidad (al crear/editar la cotización) y hacer
una regla por criterio igual a la de Oportunidades. Solo vale la pena si
Rosita **no** debe ver esas ~46 cotizaciones extra.

## Cómo probar
Entrar como Rosita (o pedirle que revise) y abrir, por ejemplo, una
oportunidad con KAM Asociado = Braulio Guzmán y su cotización. Las reglas
nuevas se aplican después de que Zoho termina de recalcular el acceso
(puede tardar unos minutos).

---

## Alcance confirmado (2026-12-15, respuesta por Teams)

> Ver y editar oportunidades de Braulio, Lorena, Jorge y Francisco Lledo.
> Ver y editar cotizaciones de Braulio, Lorena, Jorge y Francisco Lledo.

Se suman **Jorge Ancao** (id 5404724000048755001, rol Jefe de Presupuesto -
PM Equipos y Calderería Vapor, que comparte con Patricio Alarcon) y
**Francisco Lledo** (id 5404724000048753001, rol PMEV). Acceso:
**Lectura/escritura**. Esto **reemplaza** las reglas 1, 2 y 2-bis de arriba.

Como el rol de Jorge también lo tiene Alarcon, se usan reglas **por criterio**
(por persona), no por rol.

### Regla A — Oportunidades
- Oportunidades → Nueva regla → **basada en criterios**
- Nombre: `N:KAM Lorena-Braulio + Ancao-Lledo a R:Cubicador`
- Criterio (patrón **1 OR 2**):
  1. **KAM Asociado** *es* Lorena Argomedo, Braulio Guzmán
  2. **Propietario de Oportunidad** *es* Jorge Ancao Paillalef, Francisco Lledo Calvo,
     Lorena Argomedo, Braulio Guzmán
- Compartir con: **Roles → Cubicador** · Acceso: **Lectura/escritura**
- Cubre: 234 de Lorena/Braulio (KAM) + 145 de Jorge + 60 de Lledo
  (con superposición, porque muchas de Jorge/Lledo tienen KAM Lorena/Braulio).

### Regla B — Cotizaciones
Cotizaciones no tiene KAM, así que se comparte por dueño. Las cotizaciones de
oportunidades de Lorena/Braulio son de Ancao, Lledo, **Herrera y Alarcon**:
- Cotizaciones → Nueva regla → **basada en criterios**
- Nombre: `N:Cotiz KAM Lorena-Braulio + Ancao-Lledo a R:Cubicador`
- Criterio: **Propietario de Cotización** *es* Jorge Ancao Paillalef,
  Francisco Lledo Calvo, Sebastian Herrera Romero, Patricio Alarcon,
  Lorena Argomedo, Braulio Guzmán
- Compartir con: **Roles → Cubicador** · Acceso: **Lectura/escritura**
- Cubre: todas las de Jorge (84) y Lledo (57), las 41 de Herrera y 38 de Alarcon
  que son de Lorena/Braulio, y la 1 de Lorena.
- **Extra:** 13 cotizaciones de Herrera que no son de Lorena/Braulio. Si eso no
  sirve, sacar a Herrera y Alarcon del criterio y usar la vía exacta (campo KAM
  en Cotizaciones, ver 2-bis), o aceptar que Rosita no vea esas 79.
- La regla existente "R:PMEV a R:Cubicador" puede quedarse (es redundante).

### Antes de probar
- Para editar, el perfil **Vendedor MIV** (el de Rosita) debe tener **Editar**
  en Oportunidades y Cotizaciones (Configuración → Perfiles → Vendedor MIV →
  Permisos de módulo). La regla de uso compartido no da más de lo que permite el perfil.
- Ojo: la regla por criterio es fija por nombre. Si entra un nuevo KAM o
  presupuestista, hay que agregarlo a mano.
