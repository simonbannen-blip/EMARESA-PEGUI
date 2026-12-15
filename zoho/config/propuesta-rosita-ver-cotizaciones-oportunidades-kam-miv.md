# Propuesta: Rosita Zamora ve las Cotizaciones y Oportunidades de Lorena Argomedo y Braulio Guzmán

Fecha: 2026-12-15 · Estado: **propuesta, la aplica Simón desde Configuración**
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
