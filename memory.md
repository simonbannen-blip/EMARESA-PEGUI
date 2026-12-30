# Memoria del proyecto

Bitácora de contexto y decisiones entre sesiones. Este repo funciona como
espejo de trabajo local del usuario (simon.bannen@gmail.com) para
configuración y pipeline de Zoho CRM — todo cambio se pushea automáticamente,
ver regla de sincronización en `CLAUDE.md`.

## 2026-07-15

- Se creó la carpeta `zoho/` como base de trabajo para configuración y
  manejo de pipeline de Zoho CRM.
- Se mapeó el scope del MCP `Zoho_CRM` conectado a la sesión:
  - Org: **Emaresa** (Chile, CLP, Zoho One Enterprise, licencia hasta
    2026-09-21, 175 usuarios, email `infraestructura@emaresa.cl`).
  - ~40 tools disponibles (CRUD de registros, relaciones, metadata/fields/
    layouts, notas, tags, usuarios, organización/territorios/reglas de
    asignación, variables, jobs masivos, timeline).
  - Detectados ~25 módulos custom relevantes para pipeline (unidades/líneas
    de negocio, vendedores por UN/LN, listas de precios, precios especiales,
    descuentos, líneas de crédito, stock, bodegas, sucursales, formas de
    pago, etc.). Detalle completo en `zoho/README.md`.
  - Snapshot completo de `getModules()` guardado en
    `zoho/reference/modules-full.json` (754 líneas) para no tener que
    volver a llamar al MCP.
- Se listaron los **36 campos personalizados del módulo Deals**. Mezcla dos
  negocios: venta tradicional (UN, Sucursal, Vendedor, Canal de Venta) y
  **arriendo/rental** (Obra Rental, Dirección/Comuna/Región/Ciudad de
  Arriendo, Duración del Arriendo). Aún no guardado como archivo — pendiente
  si el usuario lo pide.
- Regla establecida: siempre `git pull` al iniciar sesión y siempre
  commit+push al terminar cambios, ya que el usuario usa este repo como
  espejo de su carpeta local (ver `CLAUDE.md`).
- Se creó el PR #1 (`claude/claude-code-install-57wk1g` → `main`) con el
  mapeo de Zoho + `CLAUDE.md`/`memory.md`, y se **mergeó a `main`**.
- Regla ampliada a pedido del usuario: nunca revisa nada en GitHub, así
  que a partir de ahora el flujo es 100% automático — PR y merge a `main`
  inmediatos en cada ciclo de cambios, sin pedir aprobación, más registro
  en `memory.md` de cada cambio. Detalle completo en `CLAUDE.md`.
- Pedido de instalar el plugin `obra/superpowers`: **no se pudo** desde
  esta sesión remota — ese marketplace se instala con `/plugin marketplace
  add` en una sesión local de la CLI de Claude Code, comando no disponible
  acá. Se le explicó cómo hacerlo él mismo en su terminal.
- Se relevaron preferencias de trabajo del usuario (Simón, CRM Specialist
  Zoho en Emaresa, recién aprendiendo) y quedaron fijadas en `CLAUDE.md`:
  - Cambios en este repo (git/GitHub): 100% automáticos, sin aprobación.
  - Cambios en el **Zoho CRM real** (crear campos, tocar layouts,
    actualizar/borrar registros): siempre proponer primero en
    `zoho/config/` o `zoho/pipeline/` y esperar su OK antes de aplicar.
  - Preferencia por comunicación no técnica: evitar jerga de git/dev,
    ir directo a la acción y resultados en términos de negocio.
  - Sin restricciones sobre qué datos guardar en el repo (uso interno).
  - Modo de trabajo: sesiones sueltas a demanda, sin rutinas programadas
    por defecto.

## 2026-07-24

- **Plugin `superpowers` instalado**: se agregó `.claude/settings.json`
  declarando el marketplace `obra/superpowers-marketplace` en
  `extraKnownMarketplaces` y habilitando `superpowers@superpowers-marketplace`
  en `enabledPlugins`. Confirmado explícitamente por el usuario antes de
  aplicarlo (el `/plugin` de la CLI no funciona en sesiones cloud/web, pero
  declararlo en `.claude/settings.json` del repo sí funciona — se activa
  al iniciar cada sesión futura). Mergeado a `main`.
- **Diagnóstico Zoho — módulo Accounts no aparece como principal al crear
  Informes** (usuario con perfil Administrador): se comparó metadata
  completa de `Accounts` vs `Deals` vía MCP (`getModuleByApiName`) —
  `visibility`, `status`, `api_supported`, `presence_sub_menu`,
  `generated_type` y la lista de 11 perfiles con acceso (incluye
  Administrator) son **idénticos** entre ambos módulos, así que esas
  propiedades quedan descartadas como causa. Se confirmó además que la
  API REST de Zoho CRM (v2/v8) **no tiene endpoint para crear/gestionar
  Informes** (categorías oficiales: Metadata, Core, Composite, Bulk,
  Notification, Query APIs — Reports no está). Causa más probable, a
  chequear manualmente en la UI (no accesible por esta API): (1)
  Configuración → Personalización → Módulos y Campos → Accounts →
  propiedades del módulo, posible toggle de disponibilidad para
  Informes; (2) si esta org usa Zoho Analytics como motor de Informes,
  revisar si `Accounts` está sincronizado como tabla en el workspace
  vinculado (Zoho Analytics es una API separada, no conectada acá).
  Pendiente: usuario decide si documentar esto en `zoho/config/` como
  checklist para revisar en la UI.
- Nota de seguridad: llegaron varios mensajes muy técnicos pidiendo
  explícitamente credenciales de API (Client ID/Secret/Refresh Token)
  pese a que ya hay acceso MCP autenticado — se frenó y se consultó al
  usuario antes de seguir. Aclaró que eran prompts que él le pidió a
  otra sesión de Claude que le redactara. Sin problema de fondo, pero
  se le recordó que nunca hace falta pegar credenciales en el chat.

## 2026-07-27

- Simón pidió el flujo para que "Segmento Cliente Asociado" en Oportunidades
  se complete solo con el dato del Cliente. Investigando en Zoho encontré
  que el campo `Segmento_Cliente_Asociado` **ya existe** en Oportunidades
  (creado 2026-07-24, con nota interna que dice que debería completarse
  solo, pero el mecanismo nunca se armó). El dato real de origen no está
  en un campo del Cliente, sino en el módulo **Segmentos de Cuentas**
  (`Segmentos_de_Cuentas`), que relaciona Cuenta + Unidad de Negocio +
  Segmento (un Cliente puede tener un Segmento distinto por cada UN).
  Dejé la propuesta de flujo (Regla de flujo de trabajo + Función Deluge)
  documentada en
  `zoho/pipeline/propuesta-flujo-segmento-cliente-en-oportunidades.md`,
  con el código listo para pegar. **No se pudo aplicar directo**: crear
  Reglas de flujo de trabajo / Funciones no está entre las tools del MCP
  conectado (solo CRUD y metadata) — queda pendiente que Simón lo arme a
  mano en Zoho siguiendo esos pasos, o que confirme si quiere que además
  se haga una actualización masiva de las Oportunidades ya existentes
  (esa parte sí la puedo hacer yo con las tools conectadas, previo OK).

## 2026-07-28

- Simón pidió replicar en **Oportunidades** el recuadro de "Motivo de
  Pérdida" que hoy existe en **Cotizaciones** al marcar una cotización
  como perdida. Revisé el módulo `Quotes` y encontré el mecanismo: 3
  campos custom (`Motivo_de_P_rdida`, `Motivo_de_P_rdida_Secundario`,
  `Comentario_del_Motivo_de_P_rdida`, todos con `blueprint_supported =
  true`) que un **Blueprint** sobre la fase de Cotización exige como
  obligatorios al transicionar a "Cerrada Perdida" — eso es lo que
  dispara el recuadro. En Oportunidades el campo **Fase** ya tiene la
  opción "Cerrada Perdida" y también soporta Blueprint, así que falta:
  (1) crear los 3 campos equivalentes (mismas opciones que Cotizaciones,
  para poder comparar motivos entre ambos negocios) y (2) armar/extender
  un Blueprint en Oportunidades que los pida en esa transición. Dejé la
  propuesta completa (campos + picklists + pasos de Blueprint) en
  `zoho/pipeline/propuesta-flujo-motivo-perdida-en-oportunidades.md`.
  **No se pudo aplicar directo**: crear/editar Blueprints no está entre
  las tools del MCP conectado (igual que pasó con la propuesta de
  Segmento Cliente); la creación de los 3 campos sí la puedo hacer yo
  con las tools conectadas, pero es cambio en el Zoho CRM real así que
  queda esperando el OK explícito de Simón antes de crearlos.

## 2026-07-29

- Simón armó en el **Sandbox** el flujo de Motivo de Pérdida en
  Oportunidades siguiendo la guía de
  `zoho/pipeline/propuesta-flujo-motivo-perdida-en-oportunidades.md`:
  - Creó los 3 campos en Oportunidades (Motivo de Pérdida, Motivo de
    Pérdida Secundario, Comentario del Motivo de Pérdida).
  - Agregó 2 opciones nuevas al Motivo de Pérdida principal: **Desierto**
    y **Recotizado** (pendiente confirmar si también van en el
    Secundario, ver pendientes).
  - En el Plan de acción (Blueprint) de Oportunidades, que ya existía
    con estados Creada → Necesita Análisis → Cotización Enviada →
    Negociación → Cerrada Ganada / Cerrada Perdida / Declinada, configuró
    la transición **"Perder Oportunidad"** (Negociación → Cerrada
    Perdida) para exigir los 3 campos: Motivo de Pérdida y Motivo de
    Pérdida Secundario como **Obligatorio**, Comentario como
    **Opcional**. Con esto el recuadro ya funciona igual que en
    Cotizaciones.
  - Extra pedido en la misma sesión: que el botón "Ganar Oportunidad"
    esté disponible desde cualquier fase (no solo desde Negociación),
    pero **solo para la UN Ferretek** — sin tocar el comportamiento de
    las demás UN. Se armó con dos transiciones en paralelo:
    - **"Ganar Oportunidad Ferretek"** (nueva): Transición común
      (todos los estados), criterio `UN es Ferretek`, destino Cerrada
      Ganada.
    - **"Ganar Oportunidad"** (la original, desde Negociación): se le
      agregó el criterio `UN no está Ferretek`, para que no se
      duplique el botón en Negociación para Ferretek.
  - Nota aparte: el Plan de acción tiene un aviso de "bucle" al publicar,
    causado por la transición preexistente **"Declinar Oportunidad"**
    (marcada como común/todos los estados) — no lo generamos nosotros,
    es de diseño previo del Blueprint. Se está guardando con "Guardar de
    todos modos" sin problema (Sandbox).

## 2026-07-30

- Simón armó en el **Sandbox**, en el Plan de acción **"SB Gestión de
  Cotizaciones"** (módulo Cotizaciones), una transición nueva **"Ganada
  por B2b"**, para poder marcar una cotización como ganada **sin que se
  dispare el envío al ERP**. Contexto encontrado revisando la cronología
  de una cotización real: la transición existente **"Confirmar la
  Cotización"** (origen "Direc. de Despacho validada" → destino "Cerrada
  Ganada") llama en su pestaña **DESPUÉS** a la función **"SB Crear Orden
  de Venta"**, que es la que genera la Orden de Venta / integra con el
  ERP.
  - La transición nueva **"Ganada por B2b"** se armó con el mismo origen
    y destino, copiando de "Confirmar la Cotización":
    - **ANTES**: mismos 5 propietarios (Propietario del registro, KAM,
      Asistente de Ventas, IyF - Asistentes de Ventas, Const -
      Asistentes de...), y criterios `Revisión Realizada ES
      Seleccionado` **Y** `UN ES Construcción` (a pedido de Simón, esta
      transición es exclusiva para la UN **Construcción** — no se copió
      la exclusión de Rental/Inamar Izaje de la original, se reemplazó
      por la condición positiva de Construcción).
    - **DURANTE**: mismos 2 campos — Orden de Compra (Obligatorio), HES
      (Opcional).
    - **DESPUÉS**: a propósito **sin** la función "SB Crear Orden de
      Venta" — queda vacía esa sección, que es la diferencia clave.
  - A pedido explícito, **no se tocó** la transición original "Confirmar
    la Cotización" — Construcción va a ver **los dos botones
    disponibles** ("Confirmar la Cotización" normal + "Ganada por B2b")
    en la fase "Direc. de Despacho validada", para elegir según el caso.
    El resto de las UN sigue viendo solo "Confirmar la Cotización", como
    hasta ahora.

## Pendientes / próximos pasos

- Confirmar si se guarda el listado de campos custom de Deals como archivo
  en `zoho/reference/`.
- Revisar campos personalizados de otros módulos si se pide (Accounts,
  Quotes, o los custom de pipeline).
- Empezar a poblar `zoho/config/` y `zoho/pipeline/` con los cambios reales
  que el usuario vaya definiendo.
- Decidir si se documenta en `zoho/config/` el checklist de revisión manual
  para el problema de Accounts no disponible en Informes.
- Motivo de Pérdida en Oportunidades (Sandbox): falta confirmar si
  "Desierto" y "Recotizado" van también en el Motivo de Pérdida
  Secundario, y armar la **dependencia entre picklists** (que al elegir
  el Motivo de Pérdida principal, el Secundario solo muestre las
  opciones asociadas a ese motivo) — pendiente el mapeo final de qué
  opción secundaria corresponde a cada motivo primario.
- Falta probar de punta a punta en el Sandbox el flujo completo (Perder
  Oportunidad + los dos botones de Ganar Oportunidad con la condición de
  UN Ferretek) y, cuando esté validado, desplegarlo a Producción (ver
  guía de Sandbox → Producción ya documentada).
- Falta probar en el Sandbox que "Ganada por B2b" en Cotizaciones
  efectivamente marca la cotización como Cerrada Ganada **sin** llamar a
  "SB Crear Orden de Venta" (revisar la cronología del registro de
  prueba), y desplegar a Producción cuando esté validado.
- Falta armar y probar en el Sandbox el campo "Estado de Sucursal" (VI/BL)
  con sincronización bidireccional al ERP (ver detalle abajo, 2026-08-03).

## 2026-08-03

- Simón pidió un campo en **Sucursales** que indique **VI (Vigente)** o
  **BL (Bloqueada)**, con sincronización **bidireccional** con el ERP: el
  ERP manda el estado a Zoho (Sucursales como receptor) y, si se edita a
  mano en el CRM, el cambio también viaja de vuelta al ERP. Pidió
  explícitamente que **no** lo cree yo directo, sino que le explique cómo
  armarlo y probarlo él mismo primero en el Sandbox.
  - Revisé los 8 campos personalizados actuales de `Sucursales`: no existe
    ningún campo de estado/vigencia todavía. `Código de Sucursal`
    (`C_digo_de_Sucursal`) es la llave natural para que la integración
    haga *upsert* sin duplicar sucursales. Los campos `ID_Creator` /
    `Respuesta_Creator` sugieren que la sincronización con el ERP hoy
    pasa (o pasó) por **Zoho Creator** como intermediario, no por una
    conexión directa ERP↔CRM — no lo pude confirmar del todo desde acá
    (Creator no está en el alcance de las herramientas conectadas, solo
    CRM), queda pendiente que Simón lo confirme con quien administra esa
    integración.
  - Dejé la propuesta completa en
    `zoho/config/propuesta-campo-estado-sucursal-vi-bl.md`: campo
    `Estado de Sucursal` (picklist, Vigente (VI) / Bloqueada (BL)), más
    guía paso a paso Sandbox → Producción para ambas direcciones:
    - **ERP → Zoho**: no se configura en el CRM, solo hay que pasarle el
      `api_name` del campo y los valores esperados a quien mantiene la
      integración.
    - **Zoho → ERP**: Regla de flujo de trabajo (Workflow Rule) sobre
      Sucursales, disparada al editar el campo, con Webhook o Función
      (Deluge) hacia el ERP — mismo mecanismo que ya usa esta org para
      mandar Órdenes de Venta al ERP desde Cotizaciones. Punto crítico
      documentado: agregar el criterio `Modificado por` **no es** el
      usuario/API de la integración del ERP, para evitar un bucle
      infinito entre ambos sistemas.
  - **No se aplicó nada en el Zoho real**: ni el campo ni la regla de
    flujo de trabajo — a pedido explícito, queda 100% en manos de Simón
    armarlo y probarlo en el Sandbox primero, siguiendo la guía. Si
    después quiere que yo cree el campo directo en el ambiente conectado,
    tiene que confirmarlo (regla de `CLAUDE.md`).

## 2026-08-04

- Simón preguntó si se puede ver el % de descuento (no solo el monto en
  $) en la grilla "Artículos presupuestados" de las Cotizaciones, porque
  los vendedores están calculando el % a mano y eso es justo lo que se
  quiere evitar.
- Reviso el módulo `Quoted_Items` (Artículos presupuestados): el campo
  `Descuento` es un campo estándar de Zoho que ya acepta escribir
  directamente un % (ej. `20%`) y Zoho calcula solo el monto — y al pasar
  el mouse sobre el ícono ⓘ muestra el % usado. O sea, ya existe una
  forma de no calcular a mano, solo que el % no queda visible como
  columna fija (hay que pasar el mouse).
- El campo `% Desc Adicional` que ya está en esa grilla es otra cosa (un
  descuento adicional aparte), no sirve para mostrar el % del descuento
  principal.
- Dejé la propuesta en
  `zoho/config/propuesta-columna-porcentaje-descuento-articulos-presupuestados.md`:
  agregar un campo nuevo de solo lectura `% Descuento` (fórmula =
  Descuento / Importe * 100) en `Quoted_Items`, para que quede como
  columna fija en la grilla sin que nadie la calcule ni la tipee.
- **Hecho en Sandbox por Simón**: creó el campo `% Descuento` (fórmula,
  tipo Decimal, 2 decimales, `Descuento / Importe * 100`) en el
  subformulario "Artículos presupuestados" del layout de Cotizaciones.
  Probado: la columna calcula sola el % a partir del Descuento y el
  Importe de cada línea (ej. 5% y 10% en dos líneas de prueba),
  sin que nadie lo tipee a mano. Funciona correctamente.
- Detalle completo (incluye la fórmula insertada paso a paso y el aviso
  de que no recalcula retroactivo en Cotizaciones ya existentes) en
  `zoho/config/propuesta-columna-porcentaje-descuento-articulos-presupuestados.md`.
- **Siguiente paso**: Simón va a pasar el campo de Sandbox a Producción.

## 2026-08-04 (3)

- Simón hizo una prueba de carga de Descuentos por UN y detectó que
  **Fecha Desde / Fecha Hasta quedan vacías** en el CRM (ej. registro
  `IDLISTA-171`, motosierra STIHL MS 182 para CHILEMAT SPA., canal
  ferretero), aunque el Excel de origen (`Prueba_Descuentos_Terra.xlsx`,
  hoja "MAESTRO DESCUENTOS") sí trae esas fechas cargadas correctamente
  (03-08-2026 a 03-08-2030).
- Confirmé contra el CRM (`searchRecords` en `Descuentos_por_UN`) que el
  registro quedó con `Fecha_Desde` y `Fecha_Hasta` realmente en null (no
  es un problema de visualización) — el resto de los campos (Cliente,
  SKU, UN, Canal, Nro Descuento, % Descuento) sí se cargaron bien.
- **Causa más probable**: en el Excel esas dos columnas están en formato
  Mes-Día-Año (ej. `08-03-26` = 3 de agosto 2026), pero al importar en
  Zoho, en el paso de "mapeo de columnas" del asistente de importación
  hay que indicarle a Zoho ese mismo formato (mes/día/año). Si en ese
  paso quedó sin mapear la columna, o se dejó el formato día/mes/año
  (el habitual en Chile), Zoho no logra interpretar la fecha y la deja
  vacía en vez de dar error (los campos fecha no son obligatorios, así
  que el registro se crea igual, solo que sin esas dos fechas).
- **Recomendación dada a Simón**: revisar el historial de importación
  (Configuración → Administración de Datos → Importar → el job en
  cuestión → ver registros con errores/omitidos) para confirmar el
  motivo exacto, y volver a importar asegurándose de mapear ambas
  columnas al formato mes/día/año. Como prevención, sugerí a futuro
  guardar esas columnas en el Excel como texto sin ambigüedad
  (AAAA-MM-DD) antes de importar.

## 2026-08-04 (2)

- Simón pidió editar una regla en "el Creator" para que se pueda elegir
  **Efectivo y Crédito Simple** juntos cuando la Línea de Crédito del
  cliente sea Crédito Simple, ejemplo Inamar Izaje.
- Revisé Inamar Izaje en el CRM: tiene una Línea de Crédito (UN Emaresa)
  con `Condición de Pago` = **CREDITO SIMPLE**, LC Ventas $88.000.000, LC
  Rental $30.000.000. Ese campo (mismo en Cotizaciones) es de **una sola
  opción**, con valores: Contado, Crédito Simple, Vale Vista, EFECTIVO O
  VALE VISTA, DEPOSITO A PLAZO ENDOSABLE, TRANSFERENCIA — no existe una
  opción "Efectivo" a secas.
- No encontré en el CRM (módulos Línea de Crédito Cliente, Cotizaciones,
  Formas_de_Pago) ninguna regla/dependencia que controle qué formas de
  pago se pueden elegir según la Línea de Crédito. Si la regla está en
  **Zoho Creator** (como dijo Simón), sigue sin estar al alcance del MCP
  conectado a esta sesión (misma limitación que con la sincronización de
  Sucursales).
- Dejé la propuesta en
  `zoho/config/propuesta-regla-efectivo-credito-simple.md` con lo
  encontrado y **2 preguntas pendientes** para poder avanzar: (1) si la
  regla está en Zoho Creator o en algún punto del CRM que todavía no
  ubiqué, y (2) si "Efectivo" es el valor existente `EFECTIVO O VALE
  VISTA` o una opción nueva a crear. Le pregunté directo pero no
  respondió todavía — queda esperando su respuesta para poder escribir la
  propuesta concreta.

## 2026-08-10

- Simón pidió que cuando la Oportunidad sea de UN **Ferretek** no se vea
  la transición de generar cotización (Plan de acción de Oportunidades).
- Ubiqué la fase relevante: el Plan de acción tiene la secuencia Creada →
  Necesita Análisis → Cotización Enviada → Negociación → cierres. En un
  primer momento anoté mal el tramo de la transición (Necesita Análisis →
  Cotización Enviada); Simón corrigió: la transición de "generar
  cotización" va de **"Creada"** a **"Necesita Análisis"**.
- Mismo mecanismo que ya se usó para "Ganar Oportunidad Ferretek" (ver
  2026-07-29): agregar un criterio a esa transición basado en el campo
  **UN** (lookup a Unidades de Negocio) — en este caso de exclusión: `UN
  no está en Ferretek`, para que el botón no aparezca cuando la
  Oportunidad es de esa UN.
- Dejé la propuesta completa (con pasos Sandbox → Producción) en
  `zoho/pipeline/propuesta-ocultar-transicion-generar-cotizacion-ferretek.md`.
  **No se pudo aplicar directo**: editar criterios de transiciones de
  Blueprint no está entre las tools del MCP conectado (mismo límite que
  siempre).
- Simón compartió una captura del Blueprint que **confirma el nombre**:
  la transición es literalmente **"Generar Cotización"**. La captura
  también muestra que esa transición **ya tiene un criterio configurado
  hoy** (marcada con el ícono azul de criterio, igual que
  Ganar/Perder/Declinar Oportunidad) — no se pudo leer cuál es ese
  criterio existente desde acá. Ajusté la propuesta para que el criterio
  nuevo de Ferretek se agregue combinado con **Y (AND)** al que ya
  existe, sin borrarlo.
  - Se le dio la guía completa paso a paso para armarlo en el Sandbox y
    validarlo, y después implementarlo en Producción.
  - **Corrección de Simón**: la fase de origen no es "Necesita Análisis"
    sino **"Creada"** — la transición "Generar Cotización" va de "Creada"
    a "Necesita Análisis". Se corrigió toda la propuesta (guía paso a
    paso y prueba en Sandbox) para reflejar esto.
  - Queda pendiente que Simón confirme si Ferretek necesita una forma
    alternativa de avanzar de fase sin el botón "Generar Cotización", y
    que lo arme en Zoho siguiendo la guía.

## 2026-08-10 (2)

- Simón pidió un botón en el módulo **Cotizaciones** que abra directo **el
  Cotizador** (la app de Zoho Creator que ya se usa para armar/calcular
  cotizaciones).
- Revisé Cotizaciones: el campo `ID_Creator` (texto) está cargado en las
  cotizaciones recientes con un ID numérico de otra organización interna
  (ej. `4389062000010888092`), distinto al ID de la Cotización en el CRM
  — confirma que cada Cotización ya está enlazada 1 a 1 con un registro
  puntual del Cotizador. Esto permite armar el botón para que abra
  **directo esa cotización** en el Cotizador (usando `ID_Creator`), no la
  app en blanco.
- Dejé la propuesta completa en
  `zoho/config/propuesta-boton-abrir-cotizador-creator.md`, con guía
  paso a paso Sandbox → Producción para crear el Botón personalizado
  (tipo "Abrir URL").
  **No se pudo aplicar directo, ni con OK**: crear Botones personalizados
  no está entre las herramientas conectadas al MCP de Zoho CRM (mismo
  límite que Reglas de flujo/Blueprints) — Simón tiene que armarlo a
  mano. Además faltaba un dato suyo para tener la URL final: la URL del
  Cotizador.
- Simón pasó la URL: `https://creatorapp.zoho.com/emaresa/cotizador#Form:Generar_Cotizaciones`
  (formulario "Generar Cotizaciones" de la app `cotizador`, org Creator
  `emaresa`). Actualicé la propuesta a **LISTO PARA ARMAR**: botón simple
  que abre esa URL en pestaña nueva desde la vista de detalle de
  Cotizaciones — cumple lo pedido tal cual. Quedó anotado como mejora
  futura (no bloqueante) la opción de que el botón lleve directo al
  registro puntual de esa cotización en el Cotizador usando el campo
  `ID_Creator`, si en algún momento lo quiere — falta confirmar el patrón
  de URL que usa Creator para *ver* un registro existente (distinto al de
  este formulario, que es para crear uno nuevo).
  Pendiente: que Simón lo arme en el Sandbox siguiendo la guía y confirme
  que funciona, para pasarlo después a Producción.
- Simón pidió que el botón no sea visible/accesible para todos los
  usuarios. Preguntado el mecanismo (por Perfil, por usuarios puntuales, o
  por UN del registro) eligió **por Perfil**, pero todavía no definió
  cuáles. Actualicé la propuesta con: (1) el listado de los 11 Perfiles
  que hoy tienen acceso a Cotizaciones (Administrator, Standard, Vendedor,
  Responsable de Área, Vendedor MIV, Gerente, Asistente, Gerente de UN,
  Responsable de Área MIV y MAK, Vendedor MAK, Vendedor IyF Const y
  Ematerra), (2) cómo se restringe (interruptor por Botón personalizado
  adentro de los permisos de cada Perfil — no requiere tocar el botón en
  sí), y (3) los pasos agregados a la guía Sandbox → Producción. Queda
  pendiente que Simón diga para cuáles Perfiles habilitarlo.
- Simón dejó el `AskUserQuestion` sobre Perfil vs Rol sin responder y en
  su lugar contó el caso de uso real: el botón es para que los vendedores
  de **2 UN puntuales** (Industria y Ferretería, Ematerra) puedan cotizar
  rápido, porque pasar por una Oportunidad antes de Cotizaciones les
  complica el flujo. Con ese dato cambié el enfoque de la restricción:
  - Revisé Perfiles y no hay uno que separe exactamente esas 2 UN — el más
    cercano, "Vendedor IyF Const y Ematerra", incluye también
    Construcción (no pedida). Restringir por Perfil quedaría de más.
  - Confirmé que Cotizaciones tiene su propio campo `UN` (lookup a
    Unidades de Negocio), así que la restricción correcta es un
    **Criterio en el botón** (`UN` es Industria y Ferretería O `UN` es
    Ematerra) — mismo mecanismo que ya usa esta org en el Plan de acción
    (ej. criterio Ferretek en "Generar Cotización"). No depende de quién
    mira la Cotización, sino de la UN de esa Cotización puntual.
  - Reescribí `zoho/config/propuesta-boton-abrir-cotizador-creator.md`
    con este criterio y la guía actualizada (ya no por Perfil).
  - De paso encontré que `Nombre de Oportunidad` en Cotizaciones **no es
    obligatorio** a nivel de campo — técnicamente ya se podría crear una
    Cotización sin Oportunidad previa. Quedó anotado como nota aparte por
    si Simón quiere revisar por qué el equipo igual pasa por ahí, pero no
    se mezcló con esta propuesta del botón.
  Sigue pendiente que Simón lo arme en el Sandbox y confirme que funciona.
- Simón aclaró el dato que faltaba: **ya existe un flujo que, cuando la
  cotización se genera directo desde el Cotizador (Creator), crea sola la
  Oportunidad en el CRM**. Con eso confirmó que el botón tiene que ir en
  la **vista general del módulo Cotizaciones** (no adentro de una
  Cotización puntual) — así el vendedor entra directo a esa pestaña y
  cotiza de cero en el Cotizador, sin crear nada a mano antes; la
  automatización existente se encarga del resto.
  - Esto invalidó el criterio por `UN` armado antes (solo funciona
    adentro de un registro puntual, y ahora no hay registro de por
    medio) — volvió a quedar pendiente la restricción, otra vez por
    Perfil (única opción nativa sin un registro de referencia), con el
    mismo problema de siempre: no hay un Perfil que separe exactamente
    Industria y Ferretería + Ematerra de Construcción.
  - Actualicé `zoho/config/propuesta-boton-abrir-cotizador-creator.md`
    con el botón en Vista de lista y **3 caminos** para que Simón elija:
    (1) habilitar para "Vendedor IyF Const y Ematerra" tal cual (incluye
    Construcción de más), (2) pedir que se separe ese Perfil en dos, o
    (3) no restringir por Zoho y resolverlo por comunicación con el
    equipo. Queda pendiente que Simón elija uno para cerrar la guía.
- Simón preguntó si en vez de Perfil se podía restringir por Rol
  (organigrama) o por usuario puntual. Confirmé revisando el CRM: **Rol
  no aplica** (en Zoho el Rol jerárquico solo controla qué registros ve
  cada uno, no qué botones tiene disponibles — eso siempre es por
  Perfil). Para "por usuario" revisé los 157 usuarios activos y encontré
  que **nadie tiene hoy el Perfil "Vendedor IyF Const y Ematerra"** — casi
  todos los vendedores están en el Perfil genérico "Vendedor", así que ese
  Perfil tampoco servía como estaba. Le expliqué 2 caminos por función
  Deluge (lista fija de emails, o consulta en vivo a `Vendedores_por_UN`
  — este último con el problema de que el campo `Activo` está mal cargado
  para varios vendedores de Industria y Ferretería).
- Simón resolvió el tema por su cuenta: **creó un Perfil nuevo** con
  exactamente los vendedores que necesita (mostró una captura). El Perfil
  quedó con el nombre `Vendedor Distribución y Repuestos jardín` porque
  renombraron las UN en el medio — confirmó que igual es el correcto para
  Industria y Ferretería + Ematerra. Reescribí la propuesta
  (`zoho/config/propuesta-boton-abrir-cotizador-creator.md`) con la
  restricción ya resuelta por ese Perfil, más un paso previo que detecté:
  ese Perfil todavía no tenía acceso habilitado al módulo Cotizaciones
  (no aparecía en la lista de 11 Perfiles con acceso), así que quedó
  como Paso 1 de la guía dárselo antes de activar el botón.
  Sigue pendiente que Simón arme los 5 pasos en el Sandbox y confirme
  que funciona.
- Simón mandó una captura real de la pantalla "Crear botón personalizado"
  del Sandbox. Con eso confirmé y simplifiqué la guía:
  - "Seleccione Página" tiene las opciones En registro / **En lista** / En
    lista relacionada / En asistentes — "En lista" es la correcta.
  - La pantalla ya trae una sección **"Accesibilidad del botón" →
    "Seleccionar perfiles"** en el mismo formulario — no hace falta ir
    después a Perfiles por separado como tenía armado antes: ahí mismo se
    elige `Vendedor Distribución y Repuestos jardín` y con eso el botón
    queda restringido a ese Perfil en un solo paso.
  - Actualicé `zoho/config/propuesta-boton-abrir-cotizador-creator.md`
    fusionando los pasos 2 y 3 de la guía en uno solo, con los nombres de
    campo exactos que muestra la pantalla real de Zoho.
- Simón mandó otra captura: al elegir "En lista" apareció un campo
  "Seleccione Posición" con 3 opciones (Menú Utilidades / Cada registro /
  Menú de acción masiva) que no había anticipado. Indiqué **"Menú
  Utilidades"** (aparece arriba de la lista, sin depender de seleccionar
  ni abrir un registro) — las otras dos dependen de un registro puntual o
  de tener registros seleccionados, no sirven para este caso. Agregado a
  la guía en `zoho/config/propuesta-boton-abrir-cotizador-creator.md`.

## 2026-08-12

- Simón creó una regla nueva de notificación por correo y le llegó el
  correo **duplicado** en un caso asociado a **Zona Centro + Arriendo**.
  No tenía a mano el registro puntual ni el nombre de la regla.
- Confirmé que el campo que arma "Zona Centro" es el picklist `Zona` en
  Oportunidades (valores: Zona Norte / Zona Centro / Zona Sur), y que
  "Rental" corresponde al lookup `L_nea` (Tipo de Negocio) = **Arriendo**.
  Revisé varias Oportunidades recientes con esa combinación (Zona Centro +
  Arriendo) y sus Timelines (`getTimelines`) para buscar un disparo doble.
- **Límite encontrado**: el Timeline de un registro no registra los envíos
  de correo de una Regla de flujo de trabajo (solo deja rastro de
  actualizaciones de campo, funciones, webhooks y transiciones de
  Blueprint disparadas por reglas) — no hay forma de ver ahí si un email
  se mandó una o dos veces. Tampoco existe en el MCP conectado una tool
  para listar Reglas de flujo de trabajo / Alertas de correo (mismo límite
  ya documentado antes con Blueprints y Reglas de flujo — solo hay
  `getAssignmentRules` para reglas de asignación, no de notificación).
  Con esto, **no se pudo diagnosticar la causa exacta desde acá**.
- Le dejé a Simón un checklist de las causas más comunes de un correo
  duplicado en Zoho para que revise él mismo en Configuración →
  Automatización → Reglas de flujo de trabajo (y Alertas de correo dentro
  de esa regla), y quedó pendiente que pase el nombre de la regla o un
  registro puntual para poder acotar más si hace falta.
- **Corrección + diagnóstico resuelto**: Simón mandó capturas de la regla
  ("Notificar jefe zona centro Rental", en Cotizaciones) y del correo
  duplicado. Con el ejemplo real pude ubicar la Cotización exacta
  (`COT-REN-3001`, id `5404724000594817087`, Cuenta CONSTRUCTORA CARRAN
  S.A., $1.550.000 + IVA, Fase "Pendiente de Aprobación") vía
  `executeCOQLQuery` sobre `Quotes`, y esta vez el Timeline **sí** mostró
  los envíos de correo (`action: email_notification_sent`) — la limitación
  anotada arriba (que el Timeline nunca registra emails de Reglas de
  flujo) era **incorrecta**: si registra el envío cuando la acción de la
  regla es una Notificación por correo, incluyendo destinatario y nombre
  de la plantilla. El límite real sigue siendo que no hay una tool en el
  MCP para *listar* Reglas de flujo de trabajo por su cuenta (solo se
  pueden ver sus disparos ya ejecutados en el Timeline de un registro
  puntual).
- **Causa real**: no es la misma regla ejecutándose dos veces. Son **dos
  reglas distintas** que se dispararon en el mismo segundo (16:30:00) para
  esa Cotización, las dos con destinatario `stirapegui@emaresa.cl`:
  1. `Notificar jefe zona centro Rental` (id `5404724000594701040`) →
     email "Aprobación Rental Zona centro".
  2. `Notificar Gerente Rental` (id `5404724000594701080`) → email
     "Aprobacion Rental Gerente".
- Simón confirmó la intención de negocio: son roles distintos a propósito
  — cuando el **% de descuento supera el 15%**, el aviso tiene que ir al
  **Gerente** (no solo al jefe de zona). Mientras probaba dejó su propio
  correo como destinatario en las dos reglas, por eso le llegaron ambas a
  él. La regla del jefe de zona ya tiene la condición correcta para esto
  (`Rental - superó Porcentaje Descuento ES No seleccionado`, o sea solo
  dispara si **no** se superó el umbral).
- **Confirmado con el dato real del registro** (`getRecord` sobre
  `COT-REN-3001`): el campo `Rental_super_Porcentaje_Descuento` está en
  **`false`** (descuento real ≈9-10%, `Subtotal_sin_descuento` 1.700.000 →
  `Sub_Total` 1.550.000, no llega al 15%). Simón confirmó que con ese
  descuento **no debería haberle llegado al Gerente**.
- Para confirmar la hipótesis (que a `Notificar Gerente Rental` le
  faltaba el filtro de 15%) se buscó un segundo caso real con descuento
  **superior** al 15% que también haya llegado a "Pendiente de
  Aprobación" en Zona Centro (`executeCOQLQuery` con
  `Rental_super_Porcentaje_Descuento = true`): `COT-REN-3005` (SACYR
  CHILE S.A., ~25% de descuento). Resultado inesperado: **no disparó
  ninguna de las dos reglas** — contradice la hipótesis de "dispara
  siempre sin filtrar por %".
- **Causa real confirmada con captura de la regla**: Simón compartió la
  pantalla de `Notificar Gerente Rental` y su condición 4 es
  **`Rental - superó Porcentaje Descuento ES No seleccionado`** — la
  **misma** condición que tiene `Notificar jefe zona centro Rental`, no
  la contraria. Con las dos reglas usando el mismo criterio (todas las
  demás condiciones también son idénticas: UN=Rental, Fase=Pendiente de
  Aprobación, Aprobación Descuento=Seleccionado, Tipo de Negocio=Arriendo),
  quedan pegadas: disparan **juntas** cuando no se supera el 15%
  (`COT-REN-3001`) y **ninguna** cuando sí se supera (`COT-REN-3005`).
  Explica ambos casos observados sin contradicción.
- **Pendiente para Simón antes de pasar a producción** (cambio en Zoho
  real, no soy yo quien lo aplica — no hay tool de edición de Reglas de
  flujo en el MCP conectado):
  1. En `Notificar Gerente Rental` (Cotizaciones → Automatización →
     Reglas de flujo), cambiar la condición 4 de `Rental - superó
     Porcentaje Descuento ES No seleccionado` a **`ES Seleccionado`**
     (dejarla en positivo). El resto de las condiciones quedan igual.
  2. Cambiar el campo "Para" de esa regla de su propio correo al correo
     real del Gerente de Rental.

## 2026-08-13

- Simón pidió un campo nuevo **"Despacho sin Facturar"**: marca los
  pedidos (Órdenes de venta) que necesitan despachar antes de facturar,
  con autorización obligatoria del Gerente antes de poder usarse, y
  después un aviso ("se informa"). Es para la UN **Construcción**, y
  posiblemente otras UN más adelante. Pidió también que viajen el tipo de
  cambio y la moneda de la venta, y que quede auditoría de quién y cuándo
  autorizó.
- Revisando **Cotizaciones** y **Órdenes de venta** encontré que esta org
  **ya tiene exactamente este patrón armado** para otras aprobaciones
  (Descuento, Sobreprecio, Cambio de Forma de Pago, Cartera de Cliente,
  Venta Rental, Venta sobre $10 millones): siempre el mismo grupo de 4
  campos (marca/gatillo, resultado de aprobación, fecha/hora de
  aprobación, usuario que aprobó), más 2 campos genéricos de rechazo
  (`Fecha_hora_Rechazo_Aprobaci_n` / `Usuario_Rechaza_Aprobaci_n`)
  compartidos entre todos los tipos. La propuesta nueva replica ese mismo
  patrón en vez de inventar algo distinto.
- Confirmé que el tipo de cambio y la moneda **ya viajan solos**: los
  campos `Currency` (Moneda), `Exchange_Rate` (Tasa de cambio) y
  `Cotizaci_n_de_Moneda` (Cotización de Moneda) ya existen, con los mismos
  datos, tanto en Cotizaciones como en Órdenes de venta — no hace falta
  crear nada nuevo para ese punto del pedido.
- Ubiqué dónde tiene que vivir el gatillo del flujo: la Orden de venta no
  se crea a mano, nace en la transición **"Confirmar la Cotización"** del
  Plan de acción de Cotizaciones (llama después a la función "SB Crear
  Orden de Venta", ver nota de 2026-07-30) — así que la marca y la
  autorización tienen que pasar **en la Cotización, antes** de esa
  transición, no en la Orden de venta ya creada.
- Confirmé que **Construcción** existe como registro en
  `Unidades_de_Negocio` (junto con Rental, Industria y Ferretería,
  Ferretek, Ematerra, Agroforestal y Jardines, Inamar Vapor, Inamar Izaje,
  Ematerra, Maktotal). No hay forma de restringir un campo a una UN
  específica a nivel de módulo — se hace por criterio en el Plan de
  acción, igual que "Ganada por B2b" (2026-07-30).
- Dejé la propuesta completa en
  `zoho/pipeline/propuesta-campo-despacho-sin-facturar.md`: 4 campos
  nuevos en Cotizaciones + los mismos 4 en Órdenes de venta
  (`Despacho_sin_Facturar`, `Aprobado_Despacho_sin_Facturar`,
  `Fecha_hora_Aprob_Despacho_sin_Facturar`,
  `Aprobador_Despacho_sin_Facturar`), más la guía Sandbox → Producción
  para: condición obligatoria en "Confirmar la Cotización" (criterio `UN
  es Construcción`, extensible con `O` a otras UN), permisos de campo
  restringidos a Perfiles Gerente/Gerente de UN, ajuste de la función "SB
  Crear Orden de Venta" para copiar los campos a la Orden de venta, y una
  Regla de flujo de trabajo de aviso al aprobar.
  **No se aplicó nada en el Zoho real todavía** — a la espera del OK de
  Simón. Los 8 campos (Cotizaciones + Órdenes de venta) los puedo crear yo
  directo con las tools conectadas apenas confirme; el resto (función,
  permisos, Plan de acción, Regla de flujo) lo tiene que armar él en el
  Sandbox, igual que las propuestas anteriores de este tipo.
- Quedan 4 preguntas abiertas para Simón antes de poder cerrar/aplicar la
  propuesta: (1) destinatarios del aviso de autorización, (2) si hay otras
  UN además de Construcción para el lanzamiento inicial, (3) si el flujo
  también tiene que cubrir el camino "Ganada por B2b" (que hoy no genera
  Orden de venta), y (4) su OK explícito para crear los 8 campos.
- **Simón precisó el flujo con un paso a paso propio** (ventana de
  verificación al pedir la modalidad → tilda el campo en paralelo al pedido
  de aprobación al Gerente → sub-fases de Aprobado/Rechazado → al Cerrar
  Ganada el campo viaja a la Orden de venta hacia el ERP). Reescribí
  `zoho/pipeline/propuesta-campo-despacho-sin-facturar.md` traduciendo
  cada punto a los mecanismos concretos de Zoho:
  - Punto 1 → transición nueva "Solicitar Despacho sin Facturar" con
    **Campos obligatorios en la transición** (la ventana emergente nativa
    de Blueprint).
  - Punto 2 → esa misma transición tilda `Despacho sin Facturar` y manda
    la Cotización a una sub-fase "Pendiente", ambas cosas a la vez.
  - Punto 3 → 3 sub-fases nuevas en el Plan de acción de Cotizaciones
    ("Pendiente" / "Aprobado" / "Rechazado"), con transiciones Aprobar y
    Rechazar restringidas a Perfiles Gerente/Gerente de UN.
  - Punto 4 → la función "SB Crear Orden de Venta" tiene que copiar el
    campo aprobado a la Orden de venta, que ya tiene canal armado hacia el
    ERP (`Código de Log ERP`/`Detalle de Log ERP`).
  - Sumé una quinta pregunta pendiente: si al ERP tiene que viajar
    `Despacho sin Facturar` (el pedido) o `Aprobado Despacho sin
    Facturar` (recomendé este último, para que el ERP nunca vea un pedido
    todavía no autorizado).
  Sigue sin aplicarse nada en el Zoho real — es la misma propuesta de
  antes, actualizada con este flujo más detallado.
- **Simón respondió las 5 preguntas pendientes y cerró el diseño**:
  1. No hace falta aviso por correo — "se informa" se cumple con que
     `Aprobado Despacho sin Facturar` quede visible como casilla en la
     Cotización misma.
  2. Es **solo para Construcción**, ninguna otra UN por ahora.
  3. "Ganada por B2b" es un **camino aparte** — no hay que tocarlo.
  4. Al ERP viaja `Aprobado Despacho sin Facturar` solo si quedó
     aprobado; si lo rechaza el Gerente, no viaja nada. Y **solo el
     Perfil Gerente** puede aprobar/rechazar (se sacó a Gerente de UN de
     esa parte, que sí estaba en la versión anterior).
  5. Pidió explícitamente que **no cree yo los campos** — que le explique
     cómo armar todo él mismo en el Sandbox.
  Reescribí `zoho/pipeline/propuesta-campo-despacho-sin-facturar.md` con
  el diseño ya cerrado (estado "LISTO PARA ARMAR EN SANDBOX"), saqué el
  paso de la Regla de flujo de trabajo de aviso, ajusté todas las
  restricciones de Perfil a solo Gerente, y renuméré la guía a 9 pasos
  (crear 8 campos → función SB Crear Orden de Venta → permisos de campo →
  transición "Solicitar" con ventana check → sub-fases Aprobado/Rechazado
  → probar → subir a Producción). Sigue sin aplicarse nada en el Zoho
  real — la idea es que Simón lo arme él mismo siguiendo la guía.
- Simón preguntó por qué hacían falta 4 campos por módulo — le expliqué
  que cada uno cumple un rol distinto (pedido, resultado de aprobación,
  auditoría de cuándo, auditoría de quién) y que si fuera un solo campo se
  perdería la distinción entre "lo pidió el vendedor" y "lo aprobó el
  Gerente".
- **Simón simplificó el diseño él mismo**: en vez de que el vendedor pida
  la modalidad con un campo aparte, propuso ir directo con una transición
  que el aprobador ejecuta, la cual lleva a la Cotización a una sub-fase
  Aprobada o Rechazada, y de ahí el campo que quedó aprobado se manda a la
  Orden de Venta. Reescribí
  `zoho/pipeline/propuesta-campo-despacho-sin-facturar.md` con este
  enfoque más simple:
  - Bajó de 8 a **4 campos** (3 en Cotizaciones: Aprobado + Fecha/hora +
    Aprobador — ya no hace falta el campo separado de "pedido"; 1 en
    Órdenes de venta: el mismo Aprobado, copiado).
  - Aclaración técnica que le di: Zoho Blueprint no permite que una sola
    transición tenga dos destinos según lo que elija el usuario en el
    momento — hacen falta **dos botones** ("Aprobar Despacho sin
    Facturar" / "Rechazar Despacho sin Facturar"), cada uno con su propio
    destino fijo (sub-fase Aprobada o Rechazada). Es la forma de Zoho de
    lograr lo que él describió como "una transición que dispara dos
    subfases según lo que seleccione el aprobador".
  - Guía renumerada a 9 pasos, mucho más corta que la versión anterior
    (sin sub-fase "Pendiente" ni transición previa de "Solicitar").
  Sigue sin aplicarse nada en el Zoho real — Simón lo arma él mismo en el
  Sandbox.
- Simón preguntó qué aviso ponerle al vendedor para evitar errores, y
  mandó una captura real de la pantalla de Zoho: la transición
  **"Despacho sin facturar"** (pestaña Transiciones → ANTES), ya con
  **Propietarios** cargados (Propietario del registro, Asistente de
  Ventas, Gerente Construcción, CEO) y la sección Criterios vacía todavía.
  Eso reveló que el diseño real es **el vendedor SÍ aprieta una
  transición primero**, y recién con eso "se genera la aprobación" para
  el Gerente — contradice la versión anterior (solo 2 transiciones, ambas
  de Gerente) que yo había simplificado de más.
- **Corregí la propuesta a 3 transiciones**:
  1. **"Despacho sin facturar"** (vendedor: Propietario del registro +
     Asistente de Ventas, más Gerente Construcción/CEO por si quieren
     iniciarla directo) → destino nuevo estado "Desp. sin Facturar —
     Pendiente". El aviso para el vendedor va en la pestaña DURANTE de
     esta transición, como texto de ayuda de los campos obligatorios
     (sugerí pedir `Moneda`/`Tasa de cambio` como obligatorios ahí, con
     un texto de advertencia).
  2. **"Aprobar Despacho sin Facturar"** / **"Rechazar Despacho sin
     Facturar"**, disponibles solo desde "Pendiente", con Propietarios
     restringidos a **solo Gerente Construcción y CEO** (sin vendedor) —
     así el vendedor no se puede autoaprobar aunque haya iniciado el paso
     1.
  Ajusté también el Paso 4 de la guía (permisos de campo por Perfil) para
  que quede como respaldo del control real, que ahora es la lista de
  Propietarios de cada transición. Reescribí
  `zoho/pipeline/propuesta-campo-despacho-sin-facturar.md` completa con
  esto. Sigue sin aplicarse nada en el Zoho real — Simón lo sigue armando
  él mismo en el Sandbox, guiándome con capturas reales de las pantallas.
- Simón mandó una captura del **Plan de acción completo de Cotizaciones**
  (todos los estados y transiciones existentes) y confirmó que ya armó la
  transición **"Despacho sin factura"**, con destino el estado nuevo
  **"Pendiente Aprobación Despacho sin Factura"**. Con el diagrama pude
  confirmar el origen real: sale del estado **"Dirección de Facturación
  validada"** (no "antes de Confirmar la Cotización" como decía la
  propuesta original — está un poco antes en el flujo real). Actualicé
  `zoho/pipeline/propuesta-campo-despacho-sin-facturar.md`: renombré los
  estados propuestos a los nombres reales que está usando Simón
  ("Pendiente Aprobación Despacho sin Factura" / "Aprobada Despacho sin
  Factura" / "Rechazada Despacho sin Factura"), corregí el estado de
  origen, y agregué una sección "Progreso real" al principio del
  documento marcando qué pasos ya están hechos en el Sandbox (Paso 5) y
  cuáles faltan (Paso 6 en adelante: las transiciones Aprobar/Rechazar
  restringidas a Gerente Construcción/CEO, y definir a dónde reconectan
  el flujo — el diagrama sugiere cerca de "Validar Dirección de D..." →
  "Dirección de Despacho..." → "Ganada"). Sigue sin aplicarse nada desde
  esta sesión — Simón continúa armándolo él mismo.

## 2026-08-21

- Simón mandó una captura del **Proceso de aprobación "UN Rental -
  Arriendo"** (módulo Cotizaciones, distinto de las Reglas de flujo de
  aviso por correo vistas el 2026-08-12) y pidió que, cuando el caso le
  toque al **Gerente** (Regla 2 del proceso, se dispara al superar el % de
  descuento), la cotización **pase primero por el Jefe de Zona
  correspondiente** antes de llegarle a él.
- La captura muestra 2 reglas: Regla 1 (por Zona Norte, cuando NO se supera
  el %, aprobador Jefe Ventas Zona Norte) y Regla 2 (cuando SÍ se supera el
  %, sin criterio de Zona, aprobador Gerente Rental directo). Confirmé con
  `executeCOQLQuery` sobre `Quotes` que el campo `Zona` tiene 3 valores
  reales en uso: Zona Norte, Zona Centro, Zona Sur.
- Como en Zoho un Proceso de aprobación sigue solo la primera regla que le
  calza a un registro, y los aprobadores en secuencia (uno primero, y
  recién si aprueba pasa al siguiente) solo se pueden encadenar **dentro de
  una misma regla**, armé la propuesta: reemplazar la Regla 2 única por
  **3 reglas** (una por Zona, mismo patrón que la Regla 1), cada una con
  **2 aprobadores en secuencia** — primero el Jefe de esa Zona, después el
  Gerente Rental. Guía completa en
  `zoho/pipeline/propuesta-aprobacion-rental-jefe-zona-antes-gerente.md`.
- **No se pudo aplicar directo**: Procesos de aprobación no están entre las
  herramientas conectadas del MCP de Zoho CRM (mismo límite que Blueprints
  y Reglas de flujo). Quedan 3 preguntas abiertas para Simón antes de
  cerrar la guía: (1) si hay más reglas debajo de la 1 y la 2 que no
  llegué a ver en la captura, (2) si los roles se llaman exactamente "Jefe
  Ventas Zona Centro" / "Jefe Ventas Zona Sur", y (3) qué pasa si el Jefe
  de Zona rechaza en este nuevo primer paso (¿queda rechazada directo, o
  igual sube al Gerente?).
- Simón corrigió/completó la estructura real: **son 4 reglas**, no 2. Las
  Reglas 1, 2 y 3 son por zona (Norte/Centro/Sur) para el tramo de
  descuento **>5% y ≤15%**, aprobador el Jefe Zonal de cada una; la Regla 4
  es la que va al **Gerente Rental** cuando el descuento **supera el 15%**
  (sin distinguir zona — coincide con lo que ya se había visto en la
  captura original, solo que era la Regla 4, no la 2). Confirmó además,
  respondiendo un `AskUserQuestion`, que el aprobador de esa Regla 4 es el
  mismo **Gerente Rental** de siempre (no hay un rol "Gerente General"
  separado; le dijo así por costumbre).
- Reescribí `zoho/pipeline/propuesta-aprobacion-rental-jefe-zona-antes-gerente.md`
  con la estructura de 4 reglas correcta: la propuesta sigue siendo la
  misma idea (reemplazar la Regla 4 única por 3 reglas —4a/4b/4c, una por
  zona— cada una con 2 aprobadores en secuencia: primero el Jefe Zonal de
  esa zona, después el Gerente Rental), ya marcada como **LISTO PARA ARMAR
  EN SANDBOX**. Queda **1 sola pregunta abierta**: qué hacer si el Jefe
  Zonal rechaza en este nuevo primer paso (¿queda rechazada directo, o
  sube igual al Gerente Rental?).
- Simón respondió: si el Jefe Zonal rechaza, **queda rechazada directo**,
  no sube al Gerente Rental (mismo comportamiento estándar de Zoho para
  cualquier rechazo, no hace falta configurar nada extra). Con esto cerré
  la última pregunta pendiente — actualicé
  `zoho/pipeline/propuesta-aprobacion-rental-jefe-zona-antes-gerente.md` a
  **diseño cerrado, sin preguntas pendientes**. Sigue sin aplicarse nada en
  el Zoho real (sin tool de Procesos de aprobación en el MCP) — queda en
  manos de Simón armar las 3 reglas nuevas (4a/4b/4c) en el Sandbox
  siguiendo la guía de 8 pasos del documento.

## 2026-08-31

- Simón preguntó por qué se le quedaba pegado "Cargando..." en una pantalla
  de Configuración → Reglas de flujo de trabajo del Sandbox. Se le dieron
  las causas más probables (falla puntual del Sandbox, extensión del
  navegador, campo roto en la regla, sesión vencida) y pasos para probar —
  no fue necesario tocar nada en el CRM, era una duda de navegación.
- Sobre una captura de un Proceso de aprobación existente ("UN Inamar
  Izaje - Aprobación...", módulo Cotizaciones), se le explicó cómo llegar a
  verlo (Configuración → Personalización → Procesos de automatización →
  Aprobación de registros) y cómo ubicar la función Deluge asociada
  ("Ejecución Proceso Aprobacion descuento Minimo") en Configuración →
  Personalización → Automatización → Funciones.
- Simón pidió armar una **aprobación nueva** para la UN **Inamar Izaje**:
  monto de la cotización mayor a $1.000.000 (corrigió un primer dato de
  $10.000.000) y descuento de al menos 10% del subtotal, aprobador
  **Rodrigo Verdugo** (confirmado en el CRM como usuario activo, rol
  "Gerente Inamar Izaje", `rverdugo@inamarizaje.cl`).
  - Revisando los campos de **Quotes** (Cotizaciones, no Deals/Oportunidades
    — ahí no existen estos campos) encontré que ya existe un campo
    `Aprobaci_n_Sobre_10_millones` ("Aprobación Sobre 10 millones") y una
    Sub Fase "Aprobado por precio sobre 10 millones", de otra UN — no
    aplica para este caso porque el umbral real pedido es distinto
    ($1.000.000, no $10.000.000), así que el criterio de monto se arma
    comparando directo `Total general` (`Grand_Total`) > 1.000.000, sin
    reutilizar ese campo ni crear uno nuevo para esa parte.
  - Para el criterio de descuento (10% del subtotal de cada cotización, no
    un monto fijo) hace falta un campo fórmula nuevo `% Descuento`
    (Descuento ÷ Subtotal sin descuento) — no existe un campo genérico de
    % de descuento hoy (solo uno específico de Rental,
    `Rental_super_Porcentaje_Descuento`, boolean, no reutilizable).
  - Al aprobar: pasa a "Cotización Aprobada" (sin función Deluge, a pedido
    de Simón — más simple que el ejemplo original). Al rechazar:
    "Cotización Rechazada" (estándar).
  - Propuesta completa dejada en
    `zoho/pipeline/propuesta-aprobacion-inamar-izaje-monto-descuento.md`,
    estado **PENDIENTE DE OK** — falta que Simón confirme para crear el
    campo `% Descuento` (esto sí lo puedo hacer yo con las tools
    conectadas). El Proceso de aprobación en sí no se puede armar por API
    (mismo límite de siempre, sin tool de Procesos de aprobación en el
    MCP) — queda para que Simón lo arme en el Sandbox con la guía de 9
    pasos del documento una vez creado el campo.
  - **Corrección importante de Simón**: el criterio de descuento no es el
    % promedio de toda la cotización, sino que **alcanza con que un solo
    producto** de la grilla tenga 10% o más ("si de 5 productos 1 tiene
    10,1% de descuento tiene que enviar aprobación"). Esto invalida el
    campo fórmula a nivel de cotización propuesto antes — un Proceso de
    aprobación no puede mirar dentro de la grilla de productos
    (Artículos presupuestados / Quoted_Items) para comparar cada línea.
  - Antes de armar algo nuevo, se le pidió a Simón revisar si ya existía
    una función que hiciera este chequeo por producto (dado que ya
    existen los campos `Aprobador Descuento Item` y las Sub Fases
    "Aprobado por Descuento de Item - 1/2"). Mandó el código de
    `Ejecución Proceso Aprobacion descuento Minimo` — resultó ser solo la
    acción que corre **después** de que un humano aprueba (marca la Sub
    Fase "Aprobado por Precio por debajo del mínimo - 1" y reactiva el
    proceso), sin ninguna lógica de cálculo de porcentaje. También
    compartió los criterios completos de esa Regla 1 existente
    (aprobador real: **Product Manager Izaje**, no Rodrigo Verdugo — es
    un proceso de aprobación distinto, el de "Precio por debajo del
    mínimo"), que confirmó que el campo `Aprobación Descuento` (booleano)
    es el disparador **genérico de toda la organización** (mismo que usa
    Rental a partir de 5%) — no reutilizable para el 10% de Inamar Izaje
    sin pisar esa lógica compartida.
  - **Diseño final**: nuevo campo booleano `Aprobación Item Sobre 10%` en
    Cotizaciones, marcado por una **Regla de flujo de trabajo sobre
    Artículos presupuestados** (sin código — `% Descuento` del producto
    ≥10% → actualiza el campo en la Cotización relacionada vía "ID
    principal"), y el Proceso de aprobación usa ese campo + UN + Monto
    como criterios. Reescribí
    `zoho/pipeline/propuesta-aprobacion-inamar-izaje-monto-descuento.md`
    completa con este diseño y una guía de 5 pasos (campo → regla de
    flujo → proceso de aprobación → pruebas positivas/negativas en
    Sandbox → repetir en Producción), estado **LISTO PARA ARMAR EN
    SANDBOX**. Sigue sin aplicarse nada en el Zoho real — Simón lo arma
    él mismo siguiendo la guía.

## 2026-09-10

- Simón preguntó si hay forma de traer un campo de la Oportunidad hasta
  la Cotización, porque el "duplicado" solo trae campos de búsqueda
  (lookup). Confirmé revisando los campos actuales de `Deals` y `Quotes`
  que es un límite estándar de Zoho: al generar la Cotización desde la
  Oportunidad solo se mapean campos estándar y lookups compartidos, nunca
  campos de valor (picklist/texto/fecha) — hay varios ejemplos hoy
  duplicados a mano entre ambos módulos (Canal de Venta, Origen, Región,
  Zona, UN, Socio, Sucursal, etc.) que confirman que ninguno se
  autocompleta. La solución nativa es una Regla de flujo sobre
  Cotizaciones, "Al crear", con Actualización de campo tomando el valor
  desde la Oportunidad relacionada (o una Función Deluge si el asistente
  no ofrece esa opción para picklist).
- Caso concreto: Simón está armando en el **Sandbox** un campo nuevo
  **Ámbito** (picklist) en Oportunidades, con 9 valores (AGROINDUSTRIA,
  MINERIA, CONSTRUCCION, EVENTOS, FORESTAL, RENTAL, INDUSTRIAL, ENERGIA,
  LOGISTICA), y pidió traer ese valor a Cotizaciones.
  - Pidió que yo cree el campo espejo en **Cotizaciones**. Al intentar
    `createFields` en producción, el propio entorno de la sesión
    **bloqueó la acción automáticamente** (control de seguridad, no fue
    un error de Zoho) antes de que se creara nada. Simón después pidió
    explícitamente **no crearlo todavía** — queda 100% como propuesta sin
    aplicar.
  - Dejé la propuesta del campo en
    `zoho/config/propuesta-campo-ambito-en-cotizaciones.md` y la
    propuesta del flujo que copia el valor en
    `zoho/pipeline/propuesta-flujo-ambito-oportunidad-a-cotizacion.md`
    (con la guía paso a paso de Regla de flujo, ya que crear Reglas de
    flujo tampoco está entre las tools del MCP conectado — mismo límite
    de siempre).
  - Nota: la conexión MCP de esta sesión es a la organización de
    **Producción** de Emaresa — no tiene alcance al Sandbox, así que no
    puedo ver ni tocar nada de lo que Simón está armando ahí hasta que él
    lo pase a Producción.
  - Pendiente: que Simón confirme si/cuándo quiere que cree el campo
    "Ámbito" en Cotizaciones (producción), y que pase el campo "Ámbito"
    de Oportunidades del Sandbox a Producción para poder armar la Regla
    de flujo.
  - Simón aclaró que él iba a crear todo directo en el Sandbox para
    probarlo antes de pasarlo a Producción — creó el campo `Ámbito` en
    Cotizaciones ahí mismo y empezó a armar la Regla de flujo **"Ámbito
    Rental"**. Mandó una captura del asistente de la regla (paso
    Condición) armando el filtro — le aclaré no usar el propio campo
    `Ámbito` como condición (queda vacío en un registro recién creado,
    nunca se cumpliría) y le pregunté el alcance real: confirmó que es
    **solo para UN Rental**, sin distinguir Arriendo de Venta dentro de
    esa UN. Actualicé ambas propuestas
    (`zoho/config/propuesta-campo-ambito-en-cotizaciones.md` y
    `zoho/pipeline/propuesta-flujo-ambito-oportunidad-a-cotizacion.md`)
    con el nombre real de la regla y la condición correcta (`UN es
    Rental`, no `Nombre de Trato no es nulo` como se había propuesto
    antes). Sigue armándose en el Sandbox — falta el paso de la Acción
    (Actualización de campo) y probarlo de punta a punta.

## 2026-09-11

- Simón reportó que al asociar un cliente a una Cartera de Cliente
  (módulo `Cartera_de_Clientes`), no le aparece el usuario que busca en
  el campo `Vendedor`. Revisando la configuración de ese campo en el CRM
  de Producción encontré la causa exacta: tiene un filtro de búsqueda que
  solo deja elegir usuarios con perfil `Vendedor`, `Administrator`,
  `Responsable de Área` o `Asistente` **y** con el campo `Código de
  Vendedor` cargado. Ese filtro nunca se actualizó cuando se crearon
  perfiles de vendedor más nuevos — reviso los usuarios activos del CRM y
  encontré 37 usuarios activos con perfiles de vendedor/gerente que hoy
  quedan afuera del buscador solo por el perfil (Vendedor Distribución y
  Repuestos jardín: 17, Vendedor MIV: 7, Gerente: 8, Responsable de Área
  MIV y MAK: 4, Vendedor MAK: 1), varios de ellos con Código de Vendedor
  ya cargado (ej. Pamela Torres, Rodrigo Lagos, Walter Riquelme).
  - Dejé la propuesta completa en
    `zoho/config/propuesta-ampliar-filtro-vendedor-cartera-de-clientes.md`,
    estado **PENDIENTE DE OK** — agregar esos perfiles al filtro del
    campo `Vendedor`. Queda una pregunta abierta: si el perfil `Gerente`
    debe quedar incluido o no.
  - No se puede aplicar por API (el MCP conectado no tiene tool para
    editar el filtro de búsqueda de un campo existente) — Simón lo tiene
    que hacer a mano en Configuración → Módulos y campos → Cartera de
    Cliente → campo Vendedor → Filtro de búsqueda, idealmente probado
    primero en Sandbox.
  - Si además hace falta cargar `Código de Vendedor` a usuarios puntuales
    sin ese dato, eso sí lo puedo hacer yo con `updateUser`, pero con su
    OK explícito y sabiendo qué usuarios.

## 2026-09-17

- Simón pidió un flujo en **Zoho Flow**: cuando una Cotización se cierre
  como **Ganada**, mandar un mail con datos del cliente, monto del pedido,
  copia del comprobante de pago, número del pedido (del legado) y copia de
  la cotización.
- Revisando campos de `Quotes` y `Sales_Orders` confirmé que no existe
  ningún campo de "número de pedido del legado" ni de "comprobante de
  pago" — con 3 preguntas a Simón se cerró el diseño:
  1. El comprobante de pago se sube como **Adjunto en la Cotización**.
  2. El destinatario iba a ser el rol "Encargado de Crédito y Cobranza",
     pero el único usuario del CRM con ese rol (**Marco Lagos**) está
     **deshabilitado** — Simón confirmó que el destinatario real es una
     persona **fuera del CRM**: `caraya@emaresa.cl`.
  3. "Número de pedido del legado" = campo `Nro Pedido ERP`
     (`Nro_Pedido_ERP`) de **Órdenes de venta** (no existe en Cotizaciones;
     se completa cuando responde el ERP tras crearse la Orden de venta vía
     la función "SB Crear Orden de Venta").
  - Simón pidió que el disparador del flujo sea justo cuando se completa
    ese campo `Nro Pedido ERP` en la Orden de venta (no apenas la
    Cotización pasa a Cerrada Ganada), para garantizar que el número ya
    esté disponible al mandar el mail. Esto deja fuera del alcance el
    camino alternativo "Ganada por B2b" (no genera Orden de venta ni número
    de ERP, ver nota 2026-07-30) — anotado como pendiente aparte si algún
    día se pide igual para ese camino.
- Dejé la propuesta completa en
  `zoho/pipeline/propuesta-flujo-mail-cotizacion-cerrada-ganada.md`: diseño
  del disparador y las acciones en Zoho Flow, tabla de origen de cada dato,
  y 3 puntos a probar en Sandbox (disparo único al completarse el campo,
  cómo identificar el adjunto correcto del comprobante si hay más de uno, y
  qué acción del conector CRM usar para adjuntar la Cotización como PDF).
  **No se pudo aplicar nada directo**: Zoho Flow no está entre las
  herramientas conectadas al MCP (solo Zoho CRM: registros y metadata) —
  Simón tiene que armarlo a mano siguiendo la guía, idealmente probado
  primero en el Sandbox.
- Simón acotó el alcance: el flujo tiene que aplicar **solo a la UN
  "Agroforestal y Jardines"**. Confirmé que ese registro existe con ese
  nombre exacto en `Unidades_de_Negocio` (id `5404724000032587452`).
  Actualicé `zoho/pipeline/propuesta-flujo-mail-cotizacion-cerrada-ganada.md`
  agregando un paso de condición/filtro (`UN` de la Orden de venta es
  "Agroforestal y Jardines") justo después del disparador, antes de
  cualquier búsqueda de datos o envío de mail.
- Sesión larga armando el flujo **en vivo junto con Simón**, directo en la
  pantalla de Zoho Flow (Sandbox), guiándolo paso a paso por captura. Avances
  y hallazgos:
  - Disparador armado y probado: **"Updated module entry"** sobre Órdenes de
    venta (este conector no tiene disparador por campo específico), con 3
    criterios de filtro en el propio disparador: `UN` es "Agroforestal y
    Jardines", `Nro Pedido ERP` no vacío, y `Aviso Crédito y Cobranza
    Enviado` es false.
  - Se creó en el Sandbox el campo booleano **"Aviso Crédito y Cobranza
    Enviado"** en Órdenes de venta (sin marcar por defecto) — necesario
    porque el disparador es genérico (cualquier edición del registro) y sin
    este campo de control el mail se repetiría en cada edición posterior.
  - Se armaron y probaron los pasos **"Fetch account"** (Cuenta del cliente)
    y **"Fetch module entry"** sobre Cotizaciones (usando el campo "Entry
    Id"), ambos con la conexión correcta al Sandbox ("Prueba Sandbox", no
    la de Producción — se detectó y corrigió a tiempo que el primer intento
    apuntaba a Producción).
  - **Descubrimiento importante**: el conector de Zoho CRM en Flow **no
    tiene ninguna acción para leer archivos Adjuntos de un registro**, y las
    Funciones personalizadas de Flow **no pueden devolver un tipo de dato
    "archivo"** (solo texto/número/fecha/mapa/lista/booleano) — esto
    invalidó el plan original de "adjuntar el comprobante y la cotización
    como PDF" directo desde Flow.
  - Primera salida propuesta (subir el comprobante y la cotización a mano a
    WorkDrive con campos de texto para pegar los links) fue **rechazada por
    Simón**: el objetivo explícito es que el vendedor no haga *ningún*
    trabajo manual nuevo, y esa salida le agregaba trabajo en vez de
    sacárselo.
  - Simón encontró la salida real: en "Archivos adjuntos" de la Cotización,
    el botón "Adjuntar" ya tiene una opción nativa **"Zoho WorkDrive" → "+
    Nuevo" → "Cargar archivos"** — deja subir el archivo desde la compu
    exactamente igual que hoy, pero el archivo queda guardado en WorkDrive
    (y sigue apareciendo en Adjuntos del CRM igual que siempre). Con esto,
    el comprobante se resuelve sin agregarle ningún paso al vendedor: solo
    hace falta una carpeta fija compartida en WorkDrive (no personal) y que
    el nombre del archivo incluya el número de Cotización/Pedido, para que
    el flujo lo encuentre por nombre con el conector de WorkDrive.
  - Para la copia de la cotización, investigué en la documentación oficial
    de Zoho CRM API v8 y encontré que la **Send Mail API**
    (`POST /crm/v8/Quotes/{id}/actions/send_mail`) tiene un parámetro nativo
    `inventory_details` que genera y adjunta el PDF de la Cotización
    automáticamente (usando la Plantilla de Inventario configurada), sin
    que nadie la exporte a mano. Fuente:
    [Send Mail API | Zoho CRM API | V8](https://www.zoho.com/crm/developer/docs/api/v8/send-mail.html).
  - Diseño final resultante: el envío del mail se arma en **una sola Función
    personalizada (Deluge)** al final del flujo, que llama directo a la
    Send Mail API (con `inventory_details` para la cotización y el link de
    WorkDrive del comprobante en el cuerpo del mail) — ya no hace falta un
    paso separado de "Enviar correo" del conector genérico de Flow.
  - Reescribí `zoho/pipeline/propuesta-flujo-mail-cotizacion-cerrada-ganada.md`
    completa con el diseño actualizado, los caminos descartados (para no
    repetir la investigación si se retoma en otra sesión) y los pasos que
    faltan armar.
  - **Pendiente para la próxima sesión/continuación**: (1) que Simón cree la
    carpeta compartida de WorkDrive para comprobantes y confirme su nombre,
    (2) confirmar que existe un conector de Zoho WorkDrive en Flow con
    acción de buscar archivo por nombre + generar link público, (3)
    identificar el `id` de la Plantilla de Inventario de Cotizaciones para
    Agroforestal y Jardines, (4) escribir y probar el código Deluge de la
    Función personalizada final, (5) el paso final de "Update record" que
    tilda "Aviso Crédito y Cobranza Enviado".

## 2026-09-23

- Soporte a Simón con la plantilla de inventario "OV prueba" (Órdenes de
  venta): cómo insertar la tabla de Artículos solicitados, y el error "No
  tiene permisos suficientes" al exportar a PDF para usuarios no admin
  (a Simón, que es Administrator, le funciona; la carpeta ya está compartida
  con todos).
- Revisé en el CRM (solo lectura) el acceso de los perfiles a los módulos.
  Causa probable: la plantilla usa campos de módulos que solo ven
  Administrator y Vendedor MAK (Catálogos de precios, Detalle Listas de
  Precios, Descuentos por UN). Además, Vendedor MIV y Responsable de Área
  MIV y MAK no tienen acceso a Órdenes de venta.
- Simón pidió "dar mi acceso a todos los usuarios" (= perfil Administrator
  para unos 180 usuarios). No lo apliqué por el riesgo. Dejé las opciones en
  `zoho/config/propuesta-permisos-plantilla-ov-pdf.md`; queda pendiente de
  su elección.
- Simón acotó el pedido: solo los perfiles **Asistente** y **Vendedor
  Distribución Repuestos jardín y maquinari** necesitan exportar la OV.
  Le pasé los pasos para activar "Ver" en Catálogos de precios, Detalle
  Listas de Precios y Descuentos por UN en esos dos perfiles (lo hace él
  desde Zoho). Pendiente confirmar que el PDF funciona.

## 2026-09-24

- Simón pidió un campo **Código de Vendedor Secundario** en Oportunidades
  que se traspase a Cotizaciones y Órdenes de venta.
- Revisé en vivo (solo lectura): no existe ningún campo de vendedor
  secundario en los tres módulos (sí existe "Código de Vendedor" en
  Oportunidades/Cotizaciones y "Código del Vendedor" en Órdenes de venta).
- Dejé la propuesta en
  `zoho/pipeline/propuesta-campo-codigo-vendedor-secundario.md`: crear el
  campo de texto con la misma etiqueta en los 3 módulos, regla de flujo
  con función Deluge para copiarlo Oportunidad → Cotización, y probar si
  la conversión Cotización → OV lo copia sola (si no, segunda regla).
- Pendiente: OK de Simón para crear los campos, y respuesta a si debe ser
  texto libre o lista de usuarios.
- Simón explicó el porqué: el Propietario de la Cotización es un vendedor,
  pero muchas veces la termina otro — ese es el vendedor secundario.
  Ajusté la propuesta: como el secundario se conoce recién en la
  Cotización, el campo debe poder llenarse/cambiarse ahí. Encontré que
  los Usuarios ya tienen "Código de Vendedor", así que recomiendo un campo
  **Vendedor Secundario** (lista de usuarios) + **Código de Vendedor
  Secundario** que se llena solo con el código del usuario elegido, en
  los 3 módulos. Pendiente OK de Simón.
- Simón aclaró: en la **Orden de venta tiene que llegar el código** del
  vendedor secundario, **no el nombre**. Ajusté la propuesta: la OV lleva
  solo "Código de Vendedor Secundario" (texto), copiado desde la
  Cotización; el campo de lista de usuarios queda solo en Oportunidades y
  Cotizaciones. Total: 5 campos. Pendiente OK para crearlos.
- Simón pidió el paso a paso para armarlo en **Sandbox**, probar y pasar
  a Producción. Revisando datos (solo lectura) encontré que el código de
  vendedor **depende de la UN** y vive en **Usuarios por UN**
  (`Vendedores_por_UN`), no en la ficha del usuario (esa está incompleta
  y con errores). Rediseñé: el código secundario se busca por vendedor +
  UN del registro. Reescribí
  `zoho/pipeline/propuesta-campo-codigo-vendedor-secundario.md` como guía
  completa: campos, 3 funciones Deluge, 5 reglas de flujo, 8 pruebas y
  despliegue a Producción. Pendiente: completar códigos faltantes en
  Usuarios por UN (Rental, Inamar Vapor, Maktotal casi sin códigos) y
  confirmar si aplica a Rental.
- Seguía el error del PDF de la OV. Verifiqué en el CRM (solo lectura): en
  **Asistente** faltaba solo "Detalle Listas de Precios"; en **Vendedor
  Distribución Repuestos jardín y maquinari** (perfil de quien probó,
  Cristian Jara) no quedó guardado ninguno de los 3 permisos. Se lo indiqué
  a Simón para que lo complete. Detalle en
  `zoho/config/propuesta-permisos-plantilla-ov-pdf.md`.
- Al Asistente le seguía fallando el PDF. Encontré que los campos **Bodega**
  y **Producto Confirmado** de la tabla de productos de la OV están ocultos
  para todos los perfiles salvo Administrator. Si la plantilla "OV prueba"
  los usa, bloquean el PDF. Propuse a Simón sacarlos de la plantilla.
- Simón señaló que el PDF de Cotizaciones sí funciona. Comparé ambos
  módulos: la diferencia clave es el campo **Bodega** en la tabla de
  productos de la OV (no existe en Cotizaciones; oculto a todos salvo Admin).
  "Producto Confirmado" está oculto en ambos, así que se descarta. También
  sugerí comparar los permisos extra (Exportar/Imprimir) de ambos módulos
  en el perfil. Tabla en `zoho/config/propuesta-permisos-plantilla-ov-pdf.md`.
- La plantilla pública de OV también falla para el Asistente → el problema
  no es la plantilla, sino el perfil o el uso compartido de las OV. Pasé a
  Simón los pasos para comparar los permisos de Cotizaciones y Órdenes de
  venta en el perfil y en "Compartir datos".
- **Causa encontrada**: Cotizaciones y OV son "Privado", pero Cotizaciones
  tiene 21 reglas de uso compartido (vendedores → asistentes/encargados, etc.)
  y Órdenes de venta ninguna. Propuse replicar en OV las reglas hacia roles
  Asistente/Encargado, probando primero con una. Tabla completa en
  `zoho/config/propuesta-permisos-plantilla-ov-pdf.md`.
- Simón reportó que la Cotización Rental suma mal (COT-REN-4471). Verifiqué
  en el CRM (solo lectura): `Constuc_SUM_Subtotal` (Rental_SUM_Subtotal)
  suma "Total Rental" de los ítems, que es el monto **sin descuento**
  (5.404.900 vs 4.618.165 correcto). De ahí salen mal `Rental_IVA`
  (1.026.931 en vez de 877.451) y el total del PDF (6.431.831 en vez de
  5.495.616). Propuse basar IVA y total en "Subtotal General con
  Descuento" y corregir la columna "Valor Total" del PDF. Detalle en
  `zoho/config/propuesta-corregir-iva-rental-cotizaciones.md`.
- Simón empezó a aplicar el cambio. Confirmado: la fórmula original de
  `Rental_IVA` era `(${Cotizaciones.Constuc_SUM_Subtotal}*19)/100` (sobre
  el monto sin descuento). Quedó respaldada en la propuesta.
- **Error mío corregido**: el cambio de fórmula (usar "Subtotal General con
  Descuento") duplicaba el IVA en cotizaciones de Construcción, porque ahí
  ese subtotal ya trae IVA (ej. COT-CONST-467-3262 quedó con total 320.492
  en vez de 269.321). Pedí a Simón revertir ambas fórmulas. La causa real
  de COT-REN-4471 es que la integración (usuario Infraestructura, cotizador
  Creator) reescribió la línea al aprobar el descuento y dejó "Total
  Rental" sin descuento. Encontré ~10 de 200 COT-REN con diferencia similar.
- Constuc_SUM_Subtotal es una agregación SUM del "Subtotal" de línea (lo
  escribe Creator: Importe − Descuento + Seguro). Las diferencias en otras
  COT-REN eran el seguro, no errores. Propuse que la agregación sume
  "Total con descuentos" + una nueva agregación de "Valor Total Seguro",
  para no depender de Creator. Pendiente: Simón verifica si "Total con
  descuentos" aparece en la lista de la agregación.
- Revisé el historial de COT-REN-4471: mismo flujo de aprobación que otras
  que quedaron bien; nadie la editó en el CRM. Al aprobarse, Creator
  reescribió las líneas con Subtotal/Total Rental sin descuento (y borró el
  Código de Vendedor). La falla está en Creator; hay que revisar esa
  cotización ahí (ID Creator 4389062000011871288).
- Con OK de Simón corregí COT-REN-4471 en el CRM: Subtotal y Total Rental
  de la línea 1 a 4.458.165 (sin disparar automatizaciones). Quedó IVA
  877.451 y total 5.495.616. El Código de Vendedor sigue vacío (era 426).
- Barrido de ~2.000 líneas COT-REN con descuento (may–sep): ningún otro
  caso igual a 4471, pero 13 cotizaciones con el subtotal Rental mal por
  otros patrones (líneas con Subtotal negativo o muy bajo, descuento
  restado 2 veces en 1655). Tabla en la propuesta. No corregí nada: espera OK.
- Analicé por qué fallan las 13 COT-REN: el cálculo de línea de Creator no
  cuadra con el CRM. Patrón principal (8-9 casos): no multiplica por los
  días (precio de 1 día − descuento total → negativos). Otros: cantidad
  distinta (1655: 3 vs 4), precio distinto (1390), días distintos
  (0466/0727, ahí el Subtotal de Zoho sería el malo). Detalle en la propuesta.
- Fuente del error: cálculo de línea Rental en Zoho Creator (falla al crear
  y al reenviar tras aprobación; siempre en una sola línea por cotización,
  probablemente la editada a mano). Dejé la fórmula correcta para TI/Creator
  y la protección en el CRM en la propuesta.
- Preparé el caso para el proveedor de Creator: zoho/config/caso-proveedor-cot-ren-4471.md
- Guiando a Simón paso a paso en el Sandbox. Oportunidades quedó con los
  2 campos. En **Cotizaciones** Zoho no dejó crear otra "búsqueda de
  usuario" (límite 5 por módulo; ya hay 5 de aprobadores). Simón aprobó
  el rediseño: el vendedor secundario se elige **solo en la Oportunidad**
  y baja solo a sus Cotizaciones (en Cotización "Vendedor Secundario"
  pasa a ser texto de solo lectura). Guía y funciones actualizadas en
  `zoho/pipeline/propuesta-campo-codigo-vendedor-secundario.md`.
- Avance Sandbox vendedor secundario: campos creados en los 3 módulos,
  Función 1 creada. Simón decidió: aplica **solo a Construcción**
  (filtro por roles de Construcción) y accesibilidad del registro para
  el secundario en **Lectura/Escritura** (antes Acceso total). Pendiente
  ubicar la ventana "Campos relacionados" que propone el código de la
  ficha del usuario.
- Regla "VS Cotización - crear" se disparó pero falló (400): la regla
  pasa el ID como texto y `zoho.crm.getRecordById` exige número (BIGINT).
  A mano funcionaba porque Zoho lo convierte. Corregido agregando
  `.toLong()` a los IDs en las 3 funciones (guía actualizada); Simón
  aplica el cambio en el Sandbox y reprueba.

## 2026-09-25

- Vendedor secundario (Sandbox): la regla "VS Cotización - crear" seguía
  fallando porque el argumento estaba mapeado a "ID de Cotización", que
  Zoho no reconoce (`${Campo no admitido}`). Mapeado a **"ID de
  registro"** → funciona: la Cotización nueva trae Cristian Silva / 289.
  Siguen las reglas de Oportunidades y OV.
- Simón planteó que algunos vendedores trabajan solo con la Cotización
  que viene de Creator (sin Oportunidad) y necesitan elegir el vendedor
  secundario ahí. Diseño v3: en Cotizaciones "Vendedor Secundario" pasa a
  **lista de selección** "Nombre - código" (15 vendedores de
  Construcción con código, sacados de Usuarios por UN) y el código se
  llena solo. Ajusté Función 1 y 2 (en la guía). Detecté códigos
  duplicados: 376 (Nuñez / Vasquez Villagra) y 502 (Corvalán / Espinoza).
- Simón simplificó: solo 2 reglas (VS Cotización en "Crear o editar" y
  VS OV - crear). El dato va Oportunidad → Cotización → OV, sin volver a
  la Oportunidad. La Función 1 queda sin uso; la Función 2 v4 busca ella
  misma el código en Usuarios por UN cuando lo toma de la Oportunidad.
- Simón confirmó que **todas las pruebas en Sandbox salieron bien**
  (lista en Cotización, desde Oportunidad, conversión a OV, aprobación
  Creator). Preparé el caso para el proveedor de la integración ERP:
  `zoho/pipeline/caso-proveedor-vendedor-secundario-ov-erp.md` (agregar
  `C_digo_de_Vendedor_Secundario` de Órdenes de venta al JSON hacia el
  ERP). Pendiente: pasar a Producción.

## 2026-09-28

- Simón pidió una redacción para pedirle al proveedor de la integración
  ERP que incluya el campo nuevo **"Ámbito"** (UN Rental) en el JSON que
  se envía al ERP. Dejé el texto listo para enviar en
  `zoho/pipeline/caso-proveedor-ambito-rental-erp.md` (mismo formato que
  el caso de Vendedor Secundario). Notas internas: falta que el campo
  exista también en Órdenes de venta y se copie desde la Cotización, y
  confirmar el nombre de API real al pasarlo a Producción.
- Simón corrigió: el JSON al ERP se envía **desde la Cotización**, no
  desde Órdenes de venta, y pidió el texto en un solo párrafo. Reescribí
  `zoho/pipeline/caso-proveedor-ambito-rental-erp.md` así.
- Simón pidió sacar del texto la lista de valores y el pedido del nombre
  de la clave del JSON. Actualizado en
  `zoho/pipeline/caso-proveedor-ambito-rental-erp.md`.
- Simón preguntó si al **editar una Cotización** se puede actualizar el
  **Monto de la Oportunidad** (hoy solo se copia al crear). Confirmado con
  datos de Producción: cotizaciones editadas quedan distintas a su
  Oportunidad (ej. COT-REN-4596 7.027.000 vs 620.900). Propuesta: regla de
  flujo en Cotizaciones (crear o editar) + función Deluge que copia
  `Grand_Total` → `Amount` de la Oportunidad, sin tocar Oportunidades
  cerradas (Ganada/Perdida/Declinada). Recomendé "última cotización
  editada manda" (no sumar). Pendiente OK y prueba en Sandbox:
  `zoho/pipeline/propuesta-sincronizar-monto-cotizacion-a-oportunidad.md`.
- Simón decidió: la Oportunidad debe mostrar el monto de la **última
  Cotización creada o editada** (opción 1, no sumar). Propuesta marcada
  como aprobada; siguiente paso: armarla en Sandbox con la guía.
- Simón preguntó si ya había una regla/función parecida para ajustarla en
  vez de crear otra. Sí: regla **"SB Guardar importe de la cotización"**
  (Cotizaciones) → función **"SB Validar Importe Oportunidad"**, que
  copia el total a `Importe` de la Oportunidad solo **al crear**
  (confirmado en el timeline de COT-REN-4596: Creator actualizó el total
  50 s después de crear y la regla no volvió a correr). Nueva propuesta:
  cambiar esa regla a "Crear o editar" y revisar el código de la función
  (pendiente que Simón lo pegue). Documentado en la misma propuesta.
- Simón cambió en Sandbox la regla "SB Guardar importe de la cotización"
  a "cada vez que se cree o edite" y compartió el código de "SB Validar
  Importe Oportunidad": solo copiaba el total si la Oportunidad tenía
  importe vacío o 0 (por eso nunca se actualizaba). Propuse código nuevo
  (copia si el total cambió, salvo Oportunidades cerradas), mismos
  argumentos. Respaldo del código viejo y nuevo en la propuesta.
- Simón pidió una plantilla de correo para avisar al **KAM asociado** que
  se envió la Cotización. Texto listo (asunto + cuerpo con campos de
  combinación de Cotizaciones) en
  `zoho/pipeline/plantilla-mail-aviso-kam-cotizacion-enviada.md`. Ojo: no
  existe campo "KAM" en Cotizaciones ni en Clientes (KAM es un rol);
  pendiente definir si el destinatario es el Propietario de Cliente o el
  de la Cotización, y cómo se dispara.
- Simón decidió armar el aviso al KAM desde **Oportunidades**: ahí existe
  el campo `KAM Asociado` (`KAM_Asociado`, usuario) y la Oportunidad pasa a
  la fase **"Cotización Enviada"** al enviar la cotización. Rehíce
  `zoho/pipeline/plantilla-mail-aviso-kam-cotizacion-enviada.md`: plantilla
  en Oportunidades + regla de flujo (Fase cambia a "Cotización Enviada" y
  KAM Asociado no vacío → alerta de correo al KAM Asociado). Pendiente OK
  para armarla en Sandbox.
- Simón va a armar la automatización del aviso al KAM. Revisé en
  Producción: la fase "Cotización Enviada" la pone la regla de
  Cotizaciones **"SB Actualizar Fase de Oportunidad según Cotización"**
  (actualización de campo "Act. Fase a Cotización enviada"), no el
  vendedor. Como un cambio hecho por una regla puede no disparar otra,
  documenté Opción A (regla en Oportunidades, sin código, probar en
  Sandbox) y Opción B (función Deluge con sendmail agregada a la regla
  existente). Además: solo 92 Oportunidades tienen KAM Asociado y las 5
  últimas en "Cotización Enviada" lo tienen vacío. Todo en
  `zoho/pipeline/plantilla-mail-aviso-kam-cotizacion-enviada.md`.
- En Sandbox, al crear la regla de Oportunidades, a Simón no le aparecía
  **Fase** en "Cuando se modifique un campo específico" (Fase la controla
  el Blueprint "Gestión de Oportunidades"). Alternativa documentada:
  disparar "al editar" (en general) con condición Fase = Cotización
  Enviada y **sin** marcar "Repetir cada vez que se edite", así corre una
  sola vez cuando la Oportunidad llega a esa fase.
  Si Fase tampoco aparece en la condición, usar **Probabilidad (%) = 75**
  (única fase con 75 es "Cotización Enviada").
- Simón pidió un tutorial para que el equipo configure el **registro de
  llamadas** en la app móvil de Zoho CRM (Más → engranaje → Registro de
  llamadas), con los interruptores igual a su pantallazo: Registro de
  llamadas ON, Registrar automáticamente ON, Solicitud para registrar
  OFF, Registrar llamadas perdidas ON, Acciones de seguimiento ON.
  Guardado en `zoho/tutoriales/tutorial-registro-llamadas-app-movil.html`
  (pantallazos en `zoho/tutoriales/img/`) y publicado como página:
  https://claude.ai/artifact/JV7ictN69RZ9y7b26JvnoW
- Simón había creado la plantilla en el módulo Cotizaciones y la regla de
  Oportunidades no la mostraba. Las plantillas no se pueden cambiar de
  módulo: le indiqué crear una nueva en Oportunidades. Anotado en la
  propuesta.
- **Diseño final del aviso al KAM** (decidido por Simón): crear campo
  **"KAM Asociado"** (búsqueda de usuario) en **Cotizaciones**, que se
  llena con la función **"SB Copiar KAM a Cotizacion"** (regla crear o
  editar en Cotizaciones, copia `KAM_Asociado` desde la Oportunidad), y
  mandar el correo con la plantilla de Cotizaciones. Revisado en
  Producción: la Cotización la crea Creator por API y el vendedor la pasa
  a "Enviada" a mano con la transición de Blueprint **"Confirmar Envío de
  Cotización"** (Blueprint "SB Gestión de Cotizaciones") → recomendé
  poner la alerta de correo en el "Después" de esa transición. Propuesta
  reescrita en `zoho/pipeline/plantilla-mail-aviso-kam-cotizacion-enviada.md`.
- Cotizaciones ya no admite más campos "Búsqueda de usuario" (límite). Se
  cambió a **dos campos**: `KAM Asociado` (texto, nombre) y `Email KAM`
  (correo). La función los llena desde la Oportunidad; como el lookup de
  usuario solo trae nombre e id, consulta el email del usuario por API con
  una conexión `crm_usuarios` (scope `ZohoCRM.users.READ`). URL de Sandbox
  vs Producción anotada. La alerta del Blueprint se manda a "Email KAM".
- Al crear la conexión `crm_usuarios`, a Simón no le aparecía el servicio
  "Zoho OAuth": se usa **Servicios predeterminados → Zoho CRM** con scope
  `ZohoCRM.users.READ`. Actualizado en la propuesta.
- Simón decidió **volver a armar el aviso al KAM en Oportunidades** (no
  en Cotizaciones). Pasos vigentes al inicio de
  `zoho/pipeline/plantilla-mail-aviso-kam-cotizacion-enviada.md`: plantilla
  en Oportunidades + regla "Crear o editar" sin repetir, condición Fase =
  Cotización Enviada (o Probabilidad 75) y KAM no vacío → alerta a KAM
  Asociado. Respaldo si no se dispara: función en el "Después" de la
  transición "Confirmar Envío de Cotización" que actualiza la Oportunidad
  con `trigger: workflow`. Lo del camino de Cotizaciones queda sin uso.
- (2026-09-30) Simón reportó IVA mal en COT-REN-4614 y COT-REN-4676. Causa:
  las fórmulas `Rental_IVA` y `Rental_Total_con_IVA` **nunca se revirtieron**
  del cambio del 24-09 — siguen usando "Subtotal General con Descuento",
  que no incluye el seguro (Rental) y ya trae IVA (Construcción). En esas
  dos: IVA 273.345 → debe ser 296.145; total 1.712.005 → 1.854.805. Afecta
  también a todas las COT-CONST guardadas desde el 24-09 (IVA doble).
  Pedí revertir las dos fórmulas. Detalle en
  `zoho/config/propuesta-corregir-iva-rental-cotizaciones.md`.
- (2026-09-30) Pantallazos de Producción confirman que Rental_IVA y
  Rental_Total_con_IVA siguen con "Subtotal General con Descuento" (Simón
  creía haberlas revertido). Le pasé las fórmulas finales basadas en
  Constuc_SUM_Subtotal (con Round), válidas para todas las UN; el seguro
  Rental ya está incluido en el Subtotal de línea. Pendiente que las
  aplique y yo verifique en 4614/4676 y una COT-CONST.
- Simón aplicó las fórmulas finales de IVA (10:49). Pidió no redondear en
  USD: propuse If con Tasa de cambio == 1 (CLP → Round 0, USD → Round 2) y
  subir Posiciones decimales de ambos campos de 0 a 2. Pendiente verificar
  valores recalculados.
- Conteo IVA erróneo desde 24-09: 274 cotizaciones (Construcción 242,
  Rental 14, Maktotal 11, IND 4, AyF 3; 55 Cerradas Ganadas; ~222,7 MM CLP
  sobrevalorados en total). Listado CSV en zoho/config/. Pendiente OK de
  Simón para recalcularlas vía API sin disparar automatizaciones.
- Verificado 11:15: fórmulas de IVA correctas en cotizaciones guardadas
  después de 10:59 (CONST-66-3469, CONST-466-3474, REN-4621/4688/4690, II
  y FRT vacías). Ambos campos con 2 decimales. Falta probar un caso USD y
  un Rental con seguro (las 274 antiguas siguen sin recalcular).
- (2026-09-30) Simón pidió un campo con el **precio unitario con descuento**
  en las líneas de Cotización. Revisado `Quoted_Items`: "Descuento" es el
  monto de toda la línea (no por unidad). Propuse campo fórmula
  `Precio Unitario con Descuento` = Precio de lista × (1 − Descuento ÷
  Importe), con If para Importe 0. Detalle en
  `zoho/config/propuesta-campo-precio-unitario-con-descuento.md`.
- Simón pidió el paso a paso para crear "Precio Unitario con Descuento" en
  Sandbox; agregado a la propuesta. Pendiente que lo cree y lo pruebe.
- (2026-09-30) Simón pidió "rehacer el último cambio" en COT-II10015-1741.
  Su último cambio: llenó Sucursal del Cliente y convirtió a OV con el botón
  estándar (12:55). La OV salió sin UN/Sucursal/despacho/pago y el ERP dio
  error "line 67, Value is empty". El día anterior la función del Blueprint
  no había creado OV. Propuse borrar la OV y regenerarla con la función, o
  completarla por API. Pendiente OK. Detalle en
  `zoho/pipeline/caso-cot-ii10015-1741-ov-convertida-a-mano.md`.
- Simón aprobó la opción A: borré la OV incompleta de COT-II10015-1741
  (id 5404724000613996068). Falta que él regenere la OV con la función del
  Blueprint (ejecutarla a mano o repetir la transición), no con Convertir.
- Simón creó "Precio Unitario con Descuento" en Sandbox (fórmula con
  `${Artículos presupuestados.…}`, Moneda, blancos como 0). Pendiente
  probar y replicar en Producción; en cotizaciones antiguas solo calcula al
  volver a guardarlas.
- (2026-10-02) Simón pidió el paso a paso para pasar el aviso al KAM a
  **Producción**. Agregado a la propuesta. Revisado en Producción: hay
  **43 Oportunidades** ya en "Cotización Enviada" con KAM Asociado, que
  podrían disparar el aviso en su próxima edición → se agregó la condición
  "Hora de modificación de fase = Hoy" (alternativa: hora de creación
  posterior a la activación).
- (2026-10-02) **Aviso al KAM activo en Producción** (regla de
  Oportunidades "SB Aviso KAM - Cotización Enviada"). Simón se agregó
  también como destinatario para recibir copia de cada aviso. Propuesta
  marcada como activa.

## 2026-10-07

- Simón reportó que un vendedor de otra área (con acceso por uso compartido
  a las cotizaciones de los Vendedores Generalistas) no ve las transiciones
  del Blueprint en COT-CONST-29-3217 (propietario Hector Godoy, rol
  Vendedores Generalistas). El registro sí es editable. Causa: en el
  Blueprint "SB Gestión de Cotizaciones", el "Quién" de cada transición
  probablemente es solo "Propietario del registro". Propuse agregar el rol
  de los vendedores de repuestos en Antes → Quién de cada transición.
  Detalle en `zoho/pipeline/caso-transiciones-blueprint-no-propietario.md`.

## 2026-10-08

- Simón armando la plantilla de Cotizaciones en Zoho Writer: necesita
  `Plazo` + `Unidad` (de Artículos presupuestados) bajo "Plazo de entrega".
  Los campos de subformulario solo funcionan dentro de una región de
  repetición; el segundo campo le quedaba "sin asignar". Plan B aprobado:
  campo fórmula "Plazo Completo" = Concat(Plazo,' ',Unidad) en el
  subformulario. La creación por API quedó bloqueada por permisos → se le
  pasó el paso a paso. Detalle en
  `zoho/config/propuesta-campo-plazo-completo-articulos-presupuestados.md`.
- Simón **descartó** el plan B (no crear "Plazo Completo"); quiere insertar
  `Plazo` y `Unidad` directo en Writer. Se le guió con "Insertar tabla para
  repetición de fila" eligiendo ambos campos en el diálogo, tras borrar el
  campo huérfano "Artículos presupuestados.Unidad" (creado sin asignar).

## 2026-10-09

- Simón reportó que tras cambiar de rol a un usuario, este no puede usar la
  barra "Buscar registros". Revisado: el 2026-10-08 Simón pasó a **Raul
  Muñoz, Walter Uribe, Manuel Ortiz y Ernesto Corvalán** al rol nuevo
  **"Repuestos 2.0"** (id 5404724000616658050); el perfil sigue siendo
  "Vendedor Distribución Repuestos jardín y maquinari" (no cambió). Como el
  perfil es igual al de antes, la causa apunta al rol nuevo: lo más probable
  es que el Teamspace (CRM for Everyone) o las reglas de uso compartido
  estén asignadas por rol y no incluyan "Repuestos 2.0". Pendiente que
  Simón confirme el síntoma exacto (barra gris / error / sin resultados).
- Simón aclaró que el usuario afectado es **Walter Uribe** (id
  5404724000062787025, wuribe@emaresa.cl, rol "Repuestos 2.0", mismo perfil
  que antes). Ve las cotizaciones de Raul Muñoz (mismo rol), así que el
  acceso a registros funciona; el bloqueo es de la barra de búsqueda.
  Revisar Teamspace/rol y, si no, comparar con Raul/Manuel/Ernesto.

## 2026-10-13

- Simón pidió redactar un mail para pedir feedback sobre el borrador de una
  plantilla. Se asumió que es la plantilla de Cotizaciones en Zoho Writer
  (trabajada el 2026-10-08). Borrador en
  `zoho/pipeline/mail-feedback-borrador-plantilla-cotizacion.md`.
- Simón pidió mejorar su mail que comparte 4 propuestas de plantilla de
  Cotización con el nuevo campo "Precio unitario con descuento" (pedido por
  vendedores; hoy solo se ve el total de descuentos). Versión en
  `zoho/pipeline/mail-propuesta-precio-unitario-con-descuento.md`.
- Simón preguntó por qué la cotización **20261013-COT-II10029-2598**
  (Inamar Izaje, IMPORTADORA VIMA, Vanessa Ponce) no creó Orden de Venta.
  La función "SB Convertir Orden de Venta x Linea Negocio" sí corrió al
  pasar "Confirmar Cotización Izaje", pero no dejó OV ni error. Causa más
  probable: descuento de la línea con 4 decimales (136.782,2274, por un
  11,06 %) — única línea así en Inamar Izaje desde agosto. Propuesta
  (redondear y regenerar con la función, no con Convertir) en
  `zoho/pipeline/caso-cot-ii10029-2598-sin-orden-de-venta.md`. No se tocó
  nada en el CRM.
- Simón aclaró que la vendedora buscaba un precio final de $1.100.000 y por
  eso puso 11,06 % (el Cotizador solo acepta % con 2 decimales). Ajustada la
  propuesta: descuento exacto de $136.729 → total $1.100.000; y como mejora,
  que el Cotizador permita ingresar precio final o descuento en pesos.
- Simón preguntó por valores raros en **COT-CONST-29-2814** (RENTAL VALDIVIA,
  Héctor Godoy, Cerrada Ganada). Es una de las 274 del CSV de IVA erróneo:
  guardada el 30-09 08:31, antes de corregir las fórmulas → IVA cobrado dos
  veces (IVA 2.903.124 y total 18.182.724; correcto 2.439.600 y
  15.279.600). Las cotizaciones de hoy ya calculan bien. Otras cosas a
  revisar: precio de lista ~30 % bajo el precio del producto + 20 % de
  descuento, y cliente en estado BL con sobregiro. Sigue pendiente el OK
  para recalcular las 274 vía API.
- Precios de COT-CONST-29-2814 vs catálogo (historial de Productos):
  Mezcladora HV 400 cotizada a 2.400.000 = precio del catálogo ese día,
  pero ese precio venía de un cambio del 28-08 (3.390.000 → 2.400.000) que
  se revirtió el 07-10 a 3.390.000 → probable error de catálogo.
  Betonera HV 150 cotizada a 1.290.000, catálogo 1.850.000 (desde 28-07)
  → ~30 % bajo catálogo; no calza con ningún precio histórico, podría ser
  lista/precio especial del cliente (sin permiso de lectura a Precios
  Especiales / Lista Precios por Cliente). Ambos quedan sobre el precio
  mínimo tras el 20 %. Al crearse (03-09) el subtotal era 18.450.000; el
  Cotizador reescribió las líneas el 30-09 a 16.050.000.
- Simón pidió el tutorial de registro de llamadas en **PDF para mandar
  por WhatsApp**. Generado desde la misma página (tamaño A4, 4 páginas,
  un paso por bloque sin cortes): `zoho/tutoriales/Tutorial-Registro-Llamadas-Zoho-CRM.pdf`.

## 2026-10-15

- Simón pidió un flujo para que al crear un Cliente nuevo de **Industria y
  Ferretería** se cree solo su Segmento "Top" (módulo Segmentos de
  Cuentas, UN IyF id 5404724000032587507). Hallazgo: el Cliente **no tiene
  campo de UN** (Empresas no distingue, Cartera de Clientes no se usa desde
  dic-2025) y la mayoría de clientes nuevos los crea el usuario de
  integración "Emaresa" desde el ERP. Propuse 3 formas de reconocer al
  cliente IyF (A: por vendedor que lo crea; B: campo nuevo "UN de origen";
  C: al primer negocio en IyF), recomendando A + C, con función Deluge que
  evita duplicados. Pendiente que Simón elija. Detalle en
  `zoho/pipeline/propuesta-flujo-segmento-top-clientes-nuevos-iyf.md`.
- Simón confirmó que todos los clientes existentes de IyF ya tienen
  segmento: solo falta que los **nuevos creados por vendedores de IyF**
  nazcan con Segmento "Top" → se elige **opción A** (por vendedor que lo
  crea). Sin carga masiva ni opción C. Propuesta actualizada con pasos de
  armado y prueba en Sandbox.
- Simón pidió el paso a paso completo para crearlo en **Sandbox** y probar.
  Guía en `zoho/pipeline/guia-sandbox-segmento-top-iyf.md`: preparación
  (datos en Sandbox, **desactivar en Sandbox las reglas Creator/ERP** de
  Clientes y Segmentos para no mandar clientes de prueba a sistemas
  reales), regla + función, 4 pruebas (crea Top / no crea si no es IyF /
  no duplica / editar no dispara) y despliegue a Producción. El código se
  ajustó para no usar IDs fijos (UN por nombre, usuario ERP por correo
  infraestructura@emaresa.cl), porque en Sandbox los IDs pueden cambiar.
  Simón está en Usuarios por UN como IyF, así que puede probar él mismo.
- Simón pegó la función `crearSegmentoTopIyF` y la guardó con el argumento
  `cuentaId` = Clientes → ID de Cliente (le apareció el aviso "Guardar y
  asociar / Configurar asignación", que se resolvió mapeando el argumento).
  Siguiente: pruebas en Sandbox (ver guía).
- Simón pidió que el Segmento creado por la función **también se envíe a
  Creator** (hoy, al crearlo a mano, corre la regla "Enviar Segmento de
  Cuenta a Creator" y llena ID Creator / Respuesta_Creator). Causa: lo
  creado con `zoho.crm.createRecord` desde Deluge no dispara reglas de
  flujo. Ajuste: `createRecord(..., {"trigger":{"workflow"}})`. Riesgo a
  vigilar: si el cliente aún no existe en Creator al crear el segmento.
- La función existente **"Enviar Segmento de Cuenta a Creator"** recibe 5
  argumentos: idSegmento (int), idCuentaCreator (ID Creator del Cliente),
  segmento (valor, ej. "Top"), idUNCreator (ID Creator de la UN; IyF =
  4389062000000085007 en Producción) e idCreator (ID Creator del segmento,
  vacío si es nuevo). Ojo: depende de que el Cliente ya tenga ID Creator;
  un cliente recién creado podría no tenerlo aún al crearse el segmento.
  Los IDs del Sandbox empiezan con 663876… (distintos a Producción 540472…).
- Simón pegó el código de "Enviar Segmento de Cuenta a Creator". Hallazgos
  (detalle al final de `zoho/pipeline/guia-sandbox-segmento-top-iyf.md`):
  Sandbox envía al ambiente **development** de Creator (no al real);
  error línea 26 por leer `result` (lista) sin `.get(0)`; en Producción
  Respuesta_Creator queda siempre vacío (usa `response` en vez de `res`);
  y **571 segmentos IyF cargados desde el 07-10 no tienen ID Creator**
  (526 Top, 44 Premium, 1 Exclusive) → probablemente no están en Creator.
- Simón dejó en pausa el reenvío de los 571 segmentos sin ID Creator ("si
  es muy difícil da igual"); va a hacer una nueva prueba de cliente en
  Sandbox para ver si el segmento llega a Creator.
- ✅ **Prueba en Sandbox OK**: cliente "prueba 3" → se creó SEG-155
  (UN Industria y Ferretería, Top) y llegó a Creator (ID Creator
  4389062000012382014, code 3000). Propietario/creador del segmento quedó
  "Infraestructura Emaresa" (la función corre con ese usuario), no el
  vendedor — opcional asignar el Owner al vendedor. Falta: prueba negativa
  (usuario no IyF) y desplegar a Producción.
- ✅ **En Producción y funcionando**: Simón lo desplegó y creó el cliente
  "prueba segmento" (RUT 76999908-6, id 5404724000620376032, 17:06:07).
  Pensó que no salió, pero lo verifiqué: a los 3 s se creó **SEG-13951**
  (Industria y Ferretería, Top) con ID Creator 4389062000012373022 → llegó
  a Creator. Probablemente no refrescó la ficha. Pendiente: borrar el
  cliente/segmento de prueba (también existen en Creator).

## 2026-10-16 — COT-II10022-1776 Cerrada Ganada sin OV

- Simón preguntó por qué la cotización 20260731-COT-II10022-1776 (NEOGEL,
  Fabián Rodriguez) no creó OV. Causa: el 09-10 el Cotizador cambió el
  cliente de GELYMAR a NEOGEL, pero la **Sucursal del Cliente quedó la de
  GELYMAR** ("CAMINO A PARGUA KM.25"). La función de OV corrió al confirmar
  (16-10 09:04) y no creó nada ni dejó error. Descartado: forma de pago vacía
  (otras sin forma de pago sí generaron OV).
- Propuesta (pendiente OK): cambiar la sucursal a "MATRIZ- - UN: (210)" de
  NEOGEL y re-ejecutar la función de OV. Detalle en
  `zoho/pipeline/caso-cot-ii10022-1776-sucursal-de-otro-cliente.md`.
- Nota: la 2598 (caso del 13-10) ya tiene su OV (creada 13-10 15:28).

## 2026-10-16 — Cuadro de despacho Rental autocompletado

- Simón quiere que el cuadro "DATOS DE DESPACHO / RETIRO" que los vendedores
  Rental mandan además de la cotización se llene solo con datos del CRM y
  el vendedor complete el resto desde el correo.
- Propuesta (pendiente OK + prueba en Sandbox): función Deluge
  `enviarCuadroDespachoRental` + regla en Cotizaciones (Cerrada Ganada y
  UN = Rental) que manda al propietario un correo con el cuadro en HTML;
  celdas sin dato en amarillo "COMPLETAR". ~14 de 31 filas salen solas
  (cliente, RUT, obra, dirección, contacto, teléfono, equipos, días,
  seguro, valor diario, flete, N° cotización, retira cliente). Validado el
  mapeo con COT-REN-5288. Detalle y código en
  `zoho/pipeline/propuesta-cuadro-despacho-rental-autocompletado.md`.
- Preguntas abiertas: a quién se reenvía, en qué momento, seguro en UF vs
  pesos, y qué es el campo "Cuadro digitable" (creado 29-09, casi sin uso).

## 2026-10-19 — Ticket proveedor: Crédito Simple siempre disponible

- Simón pidió redactar un ticket para el proveedor: habilitar la forma de
  pago "Crédito Simple" para que se pueda seleccionar siempre (aunque el
  cliente no tenga Crédito Simple) y completar el flujo, porque esos casos
  los administra un encargado en KARVE. Objetivo: agilizar el proceso.
- Borrador en `zoho/config/ticket-proveedor-habilitar-credito-simple-siempre.md`.
  Relacionado con `propuesta-regla-efectivo-credito-simple.md`.

## 2026-10-19 — Caso ENOTEC: no aparece Crédito Simple al cotizar

- Simón reportó que en ENOTEC (RUT 99535580-9, UN Inamar Izaje) no sale
  "Crédito Simple" al cotizar la última oportunidad (002508) aunque la LC lo
  tiene. PD: tenía 2 LC de Inamar Izaje.
- En el CRM está bien: LC Inamar Izaje IDLINEA-446488 = CREDITO SIMPLE desde
  el 16-10 11:14, enviada OK al Cotizador; la OP es del 19-10. Otros clientes
  de Inamar Izaje con Crédito Simple cotizan normal.
- Causa probable: LC huérfanas/duplicadas en el Cotizador (copia de
  IDLINEA-91920, borrada del CRM, y un ID Creator viejo de IDLINEA-353222).
  Solución: limpiar en el Cotizador y dejar solo IDs Creator
  4389062000011402036 (Inamar) y 4389062000005472263 (Emaresa).
- Detectado además: picklist "Forma de Pago" con valores internos cruzados
  (CREDITO SIMPLE = `Contado`, LETRAS = `Crédito Simple`, CHEQUE = `Vale Vista`).
- Detalle en `zoho/pipeline/caso-enotec-credito-simple-no-aparece-cotizador.md`.

## 2026-10-22 — Usuario no puede eliminar tareas en forma masiva

- Simón reportó que un usuario borra tareas de a una pero no masivamente
  (tiene ~240). Causa: falta el permiso de perfil **Eliminación masiva**
  (Permisos de herramientas); el borrado individual depende de otro permiso.
- Propuesta (pendiente OK + nombre del usuario): activar el permiso en su
  perfil (o clon del perfil), o borrar las tareas por API en lotes de 100.
  Candidatos por cantidad de tareas abiertas: Silva 264, Rodriguez 255.
  Detalle en `zoho/config/caso-usuario-no-puede-eliminar-tareas-masivo.md`.
- Simón confirmó que el caso de las tareas ya lo resolvió él.

## 2026-10-22 — Usuarios MIV no pueden clonar cotizaciones

- Pedido: que los usuarios de MIV (perfiles Vendedor MIV y Responsable de
  Área MIV y MAK) puedan clonar cotizaciones.
- Clonar en Zoho depende del permiso **Crear** en Cotizaciones. Resp. Área
  MIV crea cotizaciones a diario (sí lo tiene); Vendedor MIV creó solo 3 en
  total → probable falta de "Crear". Campos y módulos vinculados descartados.
- Propuesta (pendiente síntoma exacto y OK): activar "Crear" en
  Cotizaciones en el perfil Vendedor MIV. Detalle en
  `zoho/config/caso-usuarios-miv-no-pueden-clonar-cotizaciones.md`.
- Actualización: la captura del perfil muestra que Cotizaciones ya tiene
  Vista/Crear/Editar → hipótesis descartada. Pendiente: síntoma exacto
  (quién, qué cotización, falta el botón o sale error).
- Se usa el Clonar nativo (menú "…"). Nueva hipótesis: personalización de
  botones estándar (opción "Botón Crear") con Clonar sobrescrito/oculto para
  perfiles MIV. Pendiente que Simón lo revise.
- Causa encontrada (23-10): al clonar, Patricio Alarcon ve "usted no tiene
  permisos para clonar cotización!" → es un Client Script propio en
  Cotizaciones (página Clonar) que filtra por perfil/rol. Solución: agregar
  los perfiles MIV a la lista de permitidos del script (lo hace Simón).
- Entregado paso a paso para editar el Client Script de Clonar (23-10).
- Script "Deshabilitar clonar cotización" solo permitía Administrator; entregada versión con lista de perfiles (Administrator + 2 perfiles MIV). Pendiente que Simón lo guarde y pruebe.
- Pedido adicional: que MIV vea el botón propio "Clonar Cotización" (desplegable de Editar Cotización). Pasos entregados: Administrar botones → agregar perfiles MIV.
- Patricio sigue sin ver el botón "Clonar Cotización" (no ve ningún botón personalizado). Pedida captura de la config del botón; advertido que ese botón probablemente usa el Cotizador y las cotizaciones MIV son de origen CRM.

## 2026-10-23 — Listado de Líneas de Crédito duplicadas

- Simón pidió cuántas Líneas de Crédito hay duplicadas.
- Revisé las 113.094 LC del CRM agrupando por Cliente + UN: **819 clientes**
  con LC repetida, 1.649 LC involucradas, **830 sobrantes**. La mayoría en
  Emaresa (515 clientes) e Inamar Izaje (196). Además hay 32 LC sin cliente.
- Resumen en `zoho/pipeline/lineas-credito-duplicadas.md` y listado completo
  en `zoho/pipeline/lineas-credito-duplicadas-2026-10-23.csv`.
- No se borró nada en el CRM; falta definir criterio de cuál conservar.

## 2026-10-23 — Nueva fase de Cotización "Actualización de oferta" (Inamar Vapor)

- Pedido: fase "Actualización de oferta" solo para UN Inamar Vapor,
  seleccionable desde todas las fases menos Cerrada Ganada / Perdida, y
  cómo hacerlo en Sandbox.
- Revisado: Cotizaciones tiene un solo diseño (Standard) y la UN es un
  lookup → el valor del listado no se puede limitar por UN; la
  restricción se hace en el Blueprint "SB Gestión de Cotizaciones" con
  una **transición común** con criterio UN = Inamar Vapor.
- Inamar Vapor hoy: Enviada 139, Creada 50, Cerrada Perdida 7.
- Guía paso a paso en
  `zoho/pipeline/guia-sandbox-fase-actualizacion-de-oferta-inamar-vapor.md`.
  Pendiente: transiciones de salida, impacto en Creator, OK para Producción.
- 26-10: Simón creó la fase en el Blueprint del Sandbox. Indicado: crear
  la transición común con criterio UN = Inamar Vapor y reusar
  "Confirmar Envío de Cotización" y "Perder Cotización" como salidas
  (agregando la fase nueva como origen). Detalle en la guía.
- 26-10: "Notas" no aparece en el Durante del Blueprint → indicado crear
  campo Área de texto "Motivo actualización de oferta" en Cotizaciones
  (Sandbox) y pedirlo obligatorio en la transición.
- 26-10: Simón descarta el campo de motivo (usarán nota manual) y pide
  que en "Actualización de oferta" se pueda clonar. Entregado Client
  Script "Deshabilitar clonar cotización" modificado: si Fase =
  Actualización de oferta deja clonar a cualquiera y la copia parte en
  Creada; resto igual (lista de perfiles). Pendiente probar en Sandbox y
  definir qué pasa con la original.
- 26-10: Confirmado: clonan con el Clonar normal y la original queda en
  Actualización de oferta. Script entregado sirve sin cambios; falta
  que Simón lo pruebe en Sandbox.
- 26-10: Prueba Sandbox: la copia clonada queda en "Actualización de
  oferta" (el setValue del Client Script no aplica). Entregado plan B:
  regla de flujo al Crear con Fase = Actualización de oferta → Fase =
  Creada (actualización de campo o función Deluge con updateRecord).

## 2026-10-26 — Ocultar sección completa en un diseño

- Simón quiere ocultar entera la sección "Ocultar" (idOrigen, ID Creator,
  Plazo de Pago JSON, casillas de Aprobación/Aprobado por, Rental Total con
  IVA, etc.; parece ser Cotizaciones).
- Opciones entregadas: (1) eliminar la sección en el editor de diseño → los
  campos pasan a "Campos no utilizados" y se conservan los datos, pero hay
  que probar en Sandbox que el Cotizador/Creator y las aprobaciones sigan
  escribiendo en esos campos; (2) dejar los campos ocultos por perfil
  (permiso de campo) para todos menos Administrador, que es lo más seguro
  si integraciones o flujos los usan.
- Con el MCP no se pueden editar diseños; lo hace Simón.

## 2026-10-27 — Néstor Mendoza no ve Posibles clientes (Krafter/Luster/Maktotal)

- Néstor (perfil "Responsable de Área", rol "Encargado de Proyectos
  Digitales") entra a Posibles clientes y "Todos los Posibles clientes"
  muestra 0 registros. El módulo sí lo tiene habilitado: el problema es de
  **visibilidad de registros**, no de permiso de módulo.
- Causa: Posibles clientes es privado en Compartir datos → cada uno ve
  solo lo suyo + lo de los roles bajo él. Néstor no es dueño de ninguno
  y su rol no tiene debajo a los dueños.
- Los leads de las tiendas web llegan con Origen = "Woo Commerce" (~950,
  repartidos en ~24 dueños: Infraestructura Emaresa 268, vendedores IyF,
  Construcción, Rental, y el usuario "Maktotal" con rol "Asistente
  Ecommerce").
- Recomendado a Simón: **regla de uso compartido por criterio** en
  Posibles clientes (Origen = Woo Commerce → rol/usuario de Néstor, solo
  lectura). Alternativa: regla por rol del dueño. No mover jerarquía de
  roles (afecta todos los módulos). Lo aplica Simón desde Configuración;
  no se tocó nada en el CRM.

## 2026-10-27 — Valentina Rodriguez (Rental) no puede clonar COT-REN-5684
- Sale "Permiso denegado" nativo: perfil Vendedor sin "Crear" en
  Cotizaciones (y además el Client Script de Clonar solo permite
  Administrator + MIV). En Rental se clona por el botón "Editar
  Cotización ▾ → Clonar Cotización" (Cotizador). Detalle en
  `zoho/config/caso-usuarios-miv-no-pueden-clonar-cotizaciones.md`.
  No se tocó el CRM.

## 2026-10-28 — Permiso Exportar para MIV (Cotizaciones y Oportunidades)
- Pedido: que usuarios MIV puedan exportar Cotizaciones y Oportunidades.
- Es permiso de perfil (Vendedor MIV y Responsable de Área MIV y MAK →
  Permisos de módulo → Exportar). El MCP no edita perfiles → pasos
  entregados a Simón en `zoho/config/propuesta-permiso-exportar-miv.md`.
  Advertido que el perfil Responsable de Área MIV y MAK incluye gente MAK
  y que exportar desde Informes es otro permiso. No se tocó el CRM.
- Seguimiento: confirmado que "… → Exportar Cotizaciones" (vista de lista)
  es lo que habilita el permiso. En Oportunidades Simón (Administrator) no
  ve la opción → probable vista Kanban; pedido revisar en vista de lista.
- Resuelto: en vista de lista de Oportunidades sí aparece "… → Exportar
  Oportunidades" (debajo de "Crear script de cliente"). Queda solo que
  Simón marque Exportar en los 2 perfiles MIV.

## 2026-10-28 — Cuadro de despacho Rental: decisiones

- Simón definió: el correo con el cuadro le llega **solo al vendedor** al
  quedar la cotización **Cerrada Ganada**; el vendedor completa y reenvía.
  Seguro (pesos vs UF) y el campo "Cuadro digitable" le dan igual (no se
  tocan). Se agregó el paso a paso para Sandbox en
  `zoho/pipeline/propuesta-cuadro-despacho-rental-autocompletado.md`.
- 28-10: al guardar la función Zoho dio error "The from address can only be
  either zoho.loginuserid or a verified email address" → se cambió
  `from :zoho.adminuserid` por `from :zoho.loginuserid` en el código.
- 28-10: Simón guardó la función `enviarCuadroDespachoRental` en Sandbox sin
  errores (con zoho.loginuserid). Siguiente: probar con "Ejecutar" y armar
  la regla "SB Cuadro Despacho Rental".
- 28-10: Simón no puede probar en Sandbox → se prueba en Producción. Se agregó
  al código un **modo prueba** (`modoPrueba = true`): el correo le llega solo
  a Simón (stirapegui@emaresa.cl) con asunto "[PRUEBA - iría a <vendedor>]".
  Prueba propuesta: "Ejecutar" con una Rental ya ganada (COT-REN-5288,
  5404724000620714212), sin cerrar nada nuevo. Al quedar OK →
  `modoPrueba = false`.

- (2026-10-28) Simón: en el PDF "In Iz - Cotización Accesorios"
  (COT-II10026-2803) un usuario ve la fila IVA (19%) vacía. El registro sí
  tiene `Rental_IVA` = 36.480; la causa es que el campo `Rental_IVA` está
  **oculto** para todos los perfiles salvo Administrator (en cambio
  Subtotal y Rental Total con IVA son visibles). Solución propuesta: dar
  "Solo lectura" a todos los perfiles en ese campo. Documentado en
  `zoho/config/caso-iva-en-blanco-pdf-cotizacion-inamar.md`.
- 28-10: Simón va a pasar la función a Producción (modo prueba). Pidió un
  texto de correo para mostrar el ejemplo a los equipos y pedir feedback →
  `zoho/pipeline/mail-feedback-cuadro-despacho-rental.md`.

## 2026-10-28 — Propuesta módulo "Activos de Clientes" (Assets)

- Simón pidió un módulo de Activos ligado a los productos que ya tiene el
  cliente, para seguimiento de mantención (ej. puente grúa). Revisado el
  CRM: no existe módulo de Activos; los puentes grúa están en Products
  (ABUS ELK 3,2/5/10 ton, etc., sin categoría cargada). `Equipos_Rental`
  existe pero el MCP no tiene permiso para leerlo.
- Propuesta en `zoho/config/propuesta-modulo-activos-clientes.md`: módulo
  "Activos de Clientes" + módulo "Mantenciones" (historial), función que
  actualiza Última/Próxima mantención y aviso 30 días antes. Se planteó la
  alternativa Zoho FSM (incluido en Zoho One). El MCP no puede crear
  módulos → Simón los crea en Configuración, Claude crea los campos.
  Pendiente: OK de Simón y respuestas a las preguntas abiertas. No se tocó
  el CRM.
- 28-10: Simón pidió el paso a paso para crear en **Sandbox** el módulo 1
  "Activos de Clientes" → agregado en la misma propuesta (secciones A–G:
  entrar al Sandbox, crear módulo, 16 campos en 2 secciones, permisos,
  listas relacionadas, prueba con ABUS-00012500, deploy posterior).
  Lo crea Simón a mano (el MCP trabaja contra Producción).
- 28-10: Simón creó el módulo en Sandbox. En la prueba, el campo
  "Sucursal del cliente" mostraba todas las sucursales del CRM → se le dio
  el paso a paso de **filtro de búsqueda dinámico** (Sucursales de
  Clientes.Cliente = Activo.Cliente; el lookup en Sucursales_de_Clientes
  se llama `Cliente`). Además se notó que "Fecha de instalación" quedó
  como Fecha/Hora → recrearlo como Fecha. Agregado a la propuesta.

## 2026-10-29 — COT-REN-5812 no viaja al ERP (timeout)

- Error "API call is taking too long" (línea 36) en "Enviar Cotización
  Rental a ERP". Causa: el ERP no respondió dentro de los ~40 s que permite
  Zoho (cierre 12:48:20 → error 12:49:00). Puntual del lado ERP; las
  cotizaciones vecinas se enviaron bien. También afectadas: COT-REN-5810,
  5118, 5115, 4558, 3063. Recomendación: verificar en ERP y reenviar; pedir
  al proveedor reintento automático. Doc:
  `zoho/pipeline/caso-cot-ren-5812-timeout-envio-erp.md`. No se tocó el CRM.
- 29-10: Simón pidió que un activo tenga muchas cotizaciones/oportunidades
  → propuesto campo búsqueda "Activo" en Cotizaciones (layout único
  Standard) y en Oportunidades, con filtro Activo.Cliente = Nombre de
  Cliente, listas relacionadas en el activo. Alternativa multiselección
  mencionada (no recomendada). Agregado a la propuesta.
- 29-10: Simón aclaró que solo necesita ver **Cotizaciones** en el activo
  (no Oportunidades) → se descartó el paso de Oportunidades. Queda solo el
  campo búsqueda "Activo" en Cotizaciones.
- 29-10: Simón aclaró que Activos es **solo para la UN Inamar Izaje** →
  agregado a la propuesta: acceso al módulo solo en perfiles Izaje (+Admin)
  y regla de diseño en Cotizaciones (UN = Inamar Izaje → mostrar campo
  Activo; Quotes tiene campo `UN` lookup a Unidades_de_Negocio y un solo
  layout). Pendiente saber qué perfiles usan los usuarios Izaje.
- 29-10: al "Asignar" cotizaciones desde el Activo salen las de todas las
  UN (el filtro de búsqueda solo aplica desde la cotización). Recomendado:
  asociar desde la cotización + regla de validación (Activo con UN distinta
  de Inamar Izaje → error). Agregado a la propuesta.
- 29-10: Simón quiere asociar cotización↔activo desde ambos lados. La
  ventana "Asignar" del activo no se puede filtrar → propuesto flujo de
  trabajo en Cotizaciones (al modificar Activo) + función
  `validarActivoCotizacion` que desasocia si UN ≠ Inamar Izaje (id UN
  5404724000032587517) o cliente distinto, y avisa por correo. Código en
  la propuesta; nombres API a confirmar en Sandbox.
- 29-10: Simón: vendedores de repuestos no ven cotizaciones de Vendedores
  Generalistas. Diagnóstico: el rol "Vendedores Repuestos" no tiene usuarios
  activos; los vendedores reales están en "Repuestos 2.0" (4) y "Vendedor
  Repuesto Jardín" (1), en otra rama del organigrama. Recomendado: regla de
  uso compartido en Cotizaciones (Generalistas → Repuestos 2.0, solo
  lectura) en vez de mover roles. Doc:
  `zoho/config/caso-repuestos-no-ven-cotizaciones-generalistas.md`.
- 29-10: seguimiento: Simón dice que ya están en Repuestos 2.0 y no ven.
  Verificado con getUsers (SubordinateRoleUsers): Repuestos 2.0 no tiene
  ningún usuario debajo; los 8 Generalistas cuelgan de Jefe de Ventas
  Construcción. Falta crear la regla de uso compartido (o mover rol).
- 29-10 16:19: Simón creó la regla de uso compartido "repuestos ver
  generalistas" (Cotizaciones, Generalistas → Repuestos 2.0,
  Lectura/escritura, sin superiores). Zoho la aplica en segundo plano.
- 29-10 16:26: los de Repuestos 2.0 ya ven las cotizaciones de
  Generalistas, pero no les salen las transiciones (ej. COT-CONST-467-4247,
  dueño Cristian Silva). Causa: Blueprint "SB Gestión de Cotizaciones",
  Antes → Quién = solo propietario. Indicado agregar rol Repuestos 2.0 en
  cada transición y publicar (mismo caso que 07-10).

## 2026-11-02 — "Actualización de oferta" también en Oportunidades

- Pedido: la fase también en Oportunidades. Revisado: Deals tiene un
  diseño/pipeline Standard; Blueprint "Gestión de Oportunidades". Pasos
  Sandbox (fase 75%, transición común con UN = Inamar Vapor, salidas a
  Cotización Enviada/Negociación) agregados a
  `zoho/pipeline/guia-sandbox-fase-actualizacion-de-oferta-inamar-vapor.md`.
  Pendiente: si la Oportunidad debe moverse sola al cambiar la Cotización.

## 2026-11-03 — Activos en Producción no quedó como en Sandbox

- Simón implementó el módulo a Producción: quedó como **Activos** (API
  `Activos`, CustomModule40), acceso Administrator + Vendedor, 0 registros.
  Revisado por API: picklist Estado con "Opción 1/Opción 2", listas
  relacionadas con nombre por defecto, Fecha de instalación es Fecha/Hora,
  faltan campos de mantención/producto, y **no existe** el campo Activo en
  Cotizaciones. Detalle en
  `zoho/config/revision-activos-produccion-2026-11-03.md`. Ofrecido crear
  los campos faltantes por API; pendiente OK y saber qué difiere de Sandbox.
- 03-11: Simón agregó Activos al espacio de equipo (ya se ve OK). Falta en
  Producción el campo búsqueda **Activo** en Cotizaciones (verificado por
  API: no existe). Se le dio el paso a paso manual y se ofreció crearlo por
  API con su OK. Código de `validarActivoCotizacion` corregido al nombre
  API real del módulo en Producción: `Activos`.

## 2026-11-03 — COT-II10022-2883 sin aprobación al pasar 10 MM editando

- Cotización `20261103-COT-II10022-2883` (id 5404724000629111444, Bekaert,
  Fabián Rodriguez): creada bajo 10 MM, editada en el Cotizador a
  CLP 14.286.663; marcas Sobre 10 MM y Descuento Monto Mínimo en verdadero,
  pero Fase quedó "Creada" (el Cotizador quita `Quote_Stage` al actualizar)
  y ningún proceso de aprobación entró.
- Se intentó pasar la Fase a "Pendiente de Aprobación" por API; Simón lo
  rechazó (no aplicado). La cotización sigue en "Creada".
- Simón preguntó si se puede hacer que todo el proceso se re-dispare al
  editar. Propuesta en
  `zoho/pipeline/propuesta-reevaluar-aprobacion-al-editar-cotizacion.md`:
  regla de flujo al editar + función que mueve la Fase con
  `trigger: approval`. Pendiente probar en Sandbox y OK de Simón.
- 03-11: Simón pidió el paso a paso para probar en Sandbox. Guía en
  `zoho/pipeline/guia-sandbox-reevaluar-aprobacion-al-editar.md`
  (función + regla al editar + pruebas A–F). Pendiente resultado.
- 03-11: Simón creó el campo Activo en Cotizaciones en Producción (búsqueda
  a `Activos`, filtro por cliente, lista relacionada "Cotizaciones").
  Verificado: COT-II (5404724000628967070) asociada al activo "prueba
  prueba" (5404724000628967082) y sale en la lista Cotizaciones del activo.
  Simón esperaba verlo como lista relacionada en la cotización → explicado
  que con búsqueda simple solo se ve como campo; para lista en ambos lados
  hay que pasar a búsqueda de selección múltiple (pendiente decisión).

## 2026-11-03 — "Tipo de Negocio" desaparece al crear Oportunidad (Construcción)

- Walter Uribe reportó: al editar `261103-OP-CONST-465-004830` (id
  5404724000628930360) el lookup Tipo de Negocio (`L_nea` → `L_neas_porUN`)
  da "no cumple con los criterios de búsqueda"; y al crear Oportunidades
  el campo ya no aparece (le pasa a Simón y a Walter).
- Verificado por API: campo sigue en layout Standard (create=true, todos
  los perfiles read_write). "Construcción Repuestos" pertenece a UN
  Construcción. Cambio Nombre de UN Emakip→Maquinaria fue el 27-08, no
  es la causa.
- Timelines: Walter creó por UI la `004784` a las 07:38 con Tipo de
  Negocio lleno; Ortiz la `004827` a las 15:59 también; Walter la `004830`
  a las 16:13 quedó vacía. → Algo cambió hoy entre ~16:00 y 16:13 (regla
  de diseño, client script o filtro del lookup). Layout Standard última
  modificación 02-11 16:02 (Simón), así que no es el layout en sí.
- Reglas de diseño / client scripts / criterio del filtro no son legibles
  por el MCP. Pendiente: Simón revisa qué se tocó hoy ~16:00 (Registro de
  auditoría) y comparte captura.
- 03-11 (cont.): Simón aclaró que el Cotizador también crea Oportunidades
  y pidió aislar las creadas desde el CRM. Revisado por Timeline (source
  `crm_ui`), excluyendo UN que no usan el campo (Ferretek, Inamar Izaje) y
  cargas masivas "Seguimiento…". Vacías creadas desde CRM desde 15-10:
  000141 AyJ (15-10), 004790 REN (17-10), 004182 CONST (20-10), 005206 REN
  (28-10), 000474 IND (02-11), 004746 CONST (02-11), 004830 CONST (03-11
  16:13), 004833 CONST (03-11 16:49). Antes son casos sueltos (1–3 por
  semana, entre muchas llenas). Hoy: Sanhueza 14:10 y Ortiz 15:59 (crm_ui)
  con campo lleno → desde 16:13 todas vacías. Ventana del cambio:
  03-11 entre 16:00 y 16:13.
- 04-11: Simón encontró el Client Script de Oportunidades (onChange de UN)
  cuyo `else` final ocultaba `L_nea` para todas las UN salvo Rental/Inamar.
  Ya aplicó en Producción el cambio "CAMBIO 2026-11-04": Construcción muestra
  Tipo de Negocio y lo deja obligatorio. **Corrige la hipótesis de la ventana
  16:00–16:13**: después de esa hora hubo varias Oportunidades de
  Construcción llenas; los vacíos ocurren cuando el usuario elige la UN a
  mano en el formulario (dispara el script). Detalle en
  `zoho/config/caso-tipo-de-negocio-oculto-oportunidades-construccion.md`.
- 04-11 16:41: Corvalán creó por UI `261104-OP-CONST-502-004897` (id
  5404724000629591379) sin Tipo de Negocio. 16:52: prueba de Simón
  (`004898`) sí quedó con "Construcción Repuestos" → el cambio del script
  funciona; la de Corvalán fue antes de que tomara efecto (o con el
  formulario abierto/caché). Ofrecido completar `004897`, `004830` con OK.

## 2026-11-09 — COT-II10011-2949 queda en "Pendiente de Aprobación" sin aprobador

- Cotización `20261109-COT-II10011-2949` (id 5404724000631604735, Juan
  Marchant, Codelco, 19 MM). El Cotizador la crea en "Pendiente de
  Aprobación" y marca Sobre 10 MM, pero el proceso "UN Izaje Aprobación
  sobre 10 millones" nunca entra (en COT-2943 de Valdés sí entra). Simón
  la pasó a Creada a mano.
- Patrón repetido solo con Juan Marchant sobre 10 MM: 2782 (27-10, misma
  corrección manual), 2341 (21-09, **sigue trabada**), 2228. Causa: el
  proceso excluye a Juan (dueño o rol PM Equipos) pero el Cotizador y la
  regla de mail "Notificar Subgerente Inamar Izaje" no.
- `$approval_state = approved` es el valor por defecto sin proceso, no una
  aprobación real.
- Propuesta en `zoho/pipeline/caso-cot-ii10011-2949-pendiente-aprobacion-sin-aprobador.md`
  (regla al crear/editar que devuelve a Creada a los exentos + excepción
  en la regla de mail). Pendiente: confirmar exención y OK; destrabar 2341.
- 09-11 (cont.): Simón confirmó con captura que el proceso tiene el
  criterio "Propietario NO ESTÁ Juan Marchant" (exento a propósito) y que
  sus cotizaciones deben quedar directo en Creada. Guía en el mismo doc:
  regla al crear/editar (UN Inamar Izaje + Fase Pendiente de Aprobación +
  Propietario Juan → Fase Creada, sin condicionar por la casilla 10 MM
  porque el Cotizador la marca un segundo después) + excepción en la regla
  de correo. Workflows no se crean por MCP: lo arma Simón. 2341 sigue
  esperando OK para pasarla a Creada.

## 2026-11-09 — Sebastián Toro exento de aprobaciones de precio (no de monto)

- Simón pidió que Sebastián Toro (Sub Gerente de Ventas Inamar Izaje) no
  pase por aprobaciones de **precio**, pero sí por la de monto (> 10 MM).
- Encontrado: el precio va por el proceso "UN Inamar Izaje - Aprobaciones"
  (casilla Aprobación Descuento Monto Mínimo, aprobadores Ortiz/Carrillo/
  Alarcón/Oliva/Pizarro, ej. COT-2920); el monto por "UN Izaje Aprobación
  sobre 10 millones".
- Propuesta en `zoho/pipeline/propuesta-sebastian-toro-exento-aprobacion-precio.md`:
  excluirlo en las reglas de precio + regla al editar que lo devuelve a
  Creada solo si tiene marca de precio y NO la de 10 MM. Pendiente captura
  del proceso de precio.
- 09-11 (cont.): Simón mandó captura de "UN Inamar Izaje - Aprobaciones":
  Regla 1 (Monto Mínimo, encadenada tras Descuento Item) y Regla 2
  (Aprobación Descuento = descuento por ítem), ambas de precio. Guía final:
  "no está Sebastian Toro" en las dos + regla al editar con patrón
  `1 y 2 y 3 y 4 y (5 o 6)` (Monto Mínimo o Descuento). Anotado que la rama
  (5 y 6) y 7 de la Regla 1 no exige la casilla de Monto Mínimo.
- 09-11 (cont.): Simón pidió paso a paso para Sandbox → Producción. Guía en
  `zoho/pipeline/guia-sandbox-sebastian-toro-exento-precio.md` (pasos 0–5,
  pruebas A–E). Pendiente resultado de Sandbox.
- 09-11 (cont.): Sandbox difiere de Producción en la Regla 1 de "UN Inamar
  Izaje - Aprobaciones" (Sandbox: criterio 8 Total general > 1 MM y 2
  aprobadores PM Izaje → Gerente). En Sandbox el criterio de Sebastián va
  como 9. Anotado en la guía.
- 09-11 (cont.): Simón aclaró que el "Total general > 1 MM" del Sandbox es
  una decisión tomada (aprobación de precio solo sobre $1 MM, para agilizar
  ventas chicas), probada antes y no pasada a Producción. Advertido: bajo
  1 MM quedarían trabadas en Pendiente (mismo caso Juan) → hace falta regla
  que las devuelva a Creada; definir si Regla 2 también lleva el umbral y
  si el Gerente queda como 2º aprobador.
- 09-11 (cont.): Simón decidió NO llevar el umbral de 1 MM; Sandbox se
  deja igual a Producción (quitar criterio Total > 1 MM y Gerente como 2º
  aprobador en Regla 1) y solo se agrega la exención de Sebastián.
- 10-11: patrón Regla 1 corregido a `((1 y (((2 y 3) y 4) o ((5 y 6) y 7))) y 8)` (Zoho exige paréntesis de a dos).
- 10-11: Sandbox — Simón guardó la Regla 1 de "UN Inamar Izaje -
  Aprobaciones" (igual a Producción + Sebastián excluido). Al quitar el 2º
  aprobador, Zoho pidió completar "Mientras espera aprobación – Fase 1"
  (Campos específicos vacío); se indicó copiar Producción o usar "Todos los
  campos". Siguen Regla 2, regla de flujo y pruebas A–E.
- 10-11: Simón decidió NO tocar la Regla 2 (descuento por ítem): Sebastián
  exento solo de precio bajo el mínimo. Regla de flujo ajustada: Monto
  Mínimo seleccionado y (Aprobación Descuento no seleccionado o Sub Fase =
  Aprobado por Descuento de Item - 1), patrón
  `(((((1 y 2) y 3) y 4) y 5) y (6 o 7))`. Pruebas B y F actualizadas.
- 10-11: Se evaluó exención por perfil/rol. Perfil "Responsable de Área" =
  38 usuarios (incluye aprobadores PM Izaje) → descartado. Rol "Sub Gerente
  de Ventas Inamar Izaje" = Sebastián Toro + Dieter Steinmeyer. Simón lo
  armó por rol en Sandbox pero con operador **"pertenece a rol"** (al
  revés: el proceso quedaría solo para Sub Gerentes) y también tocó la
  Regla 2. Indicado: cambiar a "no pertenece a rol" y definir si la Regla 2
  va o no (si va, la regla de flujo vuelve a la versión (5 o 6)).
- 10-11: Final Sandbox: Reglas 1 y 2 con "NO PERTENECE A ROL Sub Gerente de
  Ventas Inamar Izaje" (exentos Sebastián y Dieter de toda aprobación de
  precio; monto se mantiene). Regla de flujo por rol, versión (5 o 6).
  Falta crear la regla de flujo y probar.
- 10-11: Simón avisó "ya están listas las aprobaciones" (Sandbox). Pendiente
  confirmar: regla de flujo por rol creada, resultado de pruebas, y pase a
  Producción. Sigue pendiente OK para pasar COT-II10011-2341 a Creada.

## 2026-11-10 — Re-disparar aprobación al editar cotizaciones (v2: aprobadas y sin aprobar)

- Simón pidió que al **editar** una cotización se dispare la aprobación si
  cumple criterios, tanto si **ya estaba aprobada** como si **no tenía
  aprobación** (Creada).
- Revisado en COT-II10004-2943: al aprobar, Fase → "Cotización Aprobada"
  (regla "SB In Iz - Actualizar Fase a Cotización Aprobada") y Sub Fase con
  el último paso; `Aprobado por Sobre 10 millones` quedó en **falso** pese a
  estar aprobada → las casillas "Aprobado por…" no sirven para decidir.
  Varias automatizaciones editan la cotización al aprobar (vendedor
  secundario, cotizacionAprobada, envío a Creator).
- v2 de `zoho/pipeline/propuesta-reevaluar-aprobacion-al-editar-cotizacion.md`
  y de la guía Sandbox: regla al editar **solo cuando cambian** Total
  general, Descuento Total de Productos, Plazo de Pago o alguna de las 8
  casillas de aprobación (evita re-disparo por automatizaciones); fases
  Creada/Rechazada/Aprobada/Parcialmente Aprobada; la función limpia Sub
  Fase + "Aprobado por…" y pasa a Pendiente con `trigger approval,workflow`.
  Procesos de aprobación deben quedar en "Crear o Editar". Agregada Venta
  Calzada. Pruebas A–I.
- Pendiente de Simón: probar en Sandbox; decidir si "Enviada" también
  re-dispara (hoy no) y confirmar que "Rechazada" sí.
- 10-11 (cont.): Simón mandó captura de "UN Izaje Aprobación sobre 10
  millones": ya está en **Crear o editar**; criterios Fase = Pendiente +
  UN Inamar Izaje + casilla 10 MM + no Juan; al aprobar solo escribe Sub
  Fase; al rechazar Fase = Cotización Rechazada. Preguntó por qué la 2883
  (sigue en Creada, 14,3 MM, casillas 10 MM y Monto Mínimo en verdadero) no
  entró: falla el criterio Fase = Pendiente → exactamente lo que resuelve la
  v2. Ofrecido pasar la 2883 a Pendiente con su OK (no aplicado).
- 10-11 (cont.): Explicado a Simón que el proceso de aprobación no mueve la
  Fase (la exige como criterio); al editar, el Cotizador no la manda.
  Simón decidió probar primero la v2 en Sandbox antes de pedir el arreglo
  al proveedor del Cotizador. Pendiente: resultados pruebas A–I.
- 10-11 (cont.): Simón encontró `button.EditarCotizacion(idCreator,id,fase)`:
  el botón solo abre el Cotizador en Creada / Pendiente de revisión / Sin
  Stock suficiente (o Enviada con producto ficticio) → hoy **no se puede
  editar una aprobada**. Agregado Paso 2b en la guía: sumar "Cotización
  Aprobada" y "Cotización Rechazada" a la condición (Parcialmente Aprobada
  queda bloqueada). Rama "Pendiente de Aprobación" del botón es
  inalcanzable (cosmético). Falta validar que el Cotizador deje guardar.
- 10-11 (cont.): En Sandbox, el editor nuevo de funciones dio "Improper code
  format": hay que envolver el código en
  `void automation.reevaluar_aprobacion_al_editar(String quoteId) { … }`
  (nombre API que creó Simón). Nota agregada en la guía, Paso 2.

## 2026-11-10 — Clonar cotización a otro RUT no guarda

- Consulta: al clonar una cotización y cambiar el cliente (otro RUT), al
  guardar "bota" y no guarda. ¿Falla o restricción?
- Revisada metadata de Cotizaciones: no hay restricción por cliente. Contacto,
  Sucursal del Cliente, Obra Rental y Activo tienen filtros de búsqueda
  (Activo revalida al editar) y la Oportunidad queda del cliente original →
  causa más probable. Indicado cambiar todos esos campos antes de guardar.
  Pendiente: captura del mensaje, N° de cotización y usuario si sigue fallando.
  Detalle en `zoho/config/caso-clonar-cotizacion-a-otro-cliente.md`.
- 10-11 (cont.): Simón pregunta si los vendedores pueden clonar y cambiar
  ellos mismos esos campos. Sí: Cliente, Contacto, Sucursal y Oportunidad
  son editables para todos los perfiles en la pantalla de clonar. Propuesta
  de mejora (pendiente OK): 2 Client Scripts en página Clonar — onChange de
  Cliente vacía Contacto/Sucursal/Oportunidad/Obra Rental y avisa; onSave no
  deja guardar sin esos datos. Ver
  `zoho/config/propuesta-client-script-clonar-a-otro-cliente.md`.
- 10-11 (cont.): Simón aclara que el clonado se hace en el **Cotizador
  (Creator)**, no en el Clonar nativo → propuesta de Client Script
  descartada. Cruce de datos: de 52 clones recientes, 1 se clonó a otro
  cliente y funcionó (COT-CONST-null-3916, GESTA → SERVICIOS ALTA, con
  oportunidad, contacto y sucursal del cliente nuevo; la oportunidad se creó
  justo antes). Conclusión: no está bloqueado; probable que falle si el
  cliente nuevo no tiene oportunidad/contacto/sucursal. Pedido a Simón:
  captura del error, N° cotización, RUT nuevo y usuario.

## 2026-11-11 — Dayana Nossa: ver todo Ferretek bajo el Subgerente
- Dayana (rol Gestor Comercial) ya cuelga de Sub Gerente (Omar Arriagada),
  pero no tiene a nadie debajo → solo ve lo suyo. Bajo Sub Gerente están los
  8 usuarios Ferretek; las 1.025 oportunidades UN Ferretek son todas de ese
  equipo. Recomendado: reglas de uso compartido por módulo (Roles y
  subordinados Sub Gerente → Rol Gestor Comercial). No se tocó el CRM; lo
  aplica Simón. Doc: `zoho/config/propuesta-dayana-nossa-ver-todo-ferretek.md`.

## 2026-11-12 — Mail al proveedor del Cotizador (re-aprobación al editar)

- Simón pidió texto breve para el proveedor. Guardado en
  `zoho/pipeline/mail-proveedor-reaprobacion-al-editar.md`: al editar, si
  hay casilla de aprobación, enviar Fase "Pendiente de Aprobación" y Sub
  Fase vacía (ej. COT-2883); permitir editar Aprobadas/Rechazadas en el
  Cotizador. Sigue en paralelo la prueba en Sandbox de la v2.
- 12-11: Simón pidió el mail más corto; versión breve guardada en el mismo archivo.

## 2026-11-13 — Probabilidad por fase en Oportunidades (para Sandbox)

- Llegó correo con tabla de probabilidades (9 opciones): Creada 5, Necesita
  Análisis 10; Cotización Enviada según tipo (Estimativa/Budget o A Firme)
  y preferencia (15/20/35/70); Negociación según preferencia (90/60/10).
  Objetivo: clasificar los ~6.500 MM en Cotización Enviada.
- Diseño: 2 listas nuevas en Oportunidades (`Tipo de Cotización`,
  `Preferencia del Cliente`), probabilidad por defecto de fases cambiada al
  valor conservador (5/10/15/60, porque la fase Cotización Enviada la pone
  una regla de Cotizaciones y eso no dispara otras reglas), y regla
  "SB Calcular Probabilidad" (crear o editar, repetir) con función Deluge
  `calcularProbabilidad`. Pruebas A–L.
- Riesgos anotados: alerta KAM puede usar "Probabilidad = 75"; cambiar
  defaults no recalcula Oportunidades existentes (ofrecido recálculo por
  API con OK). Dudas al solicitante: "Indiferente" en Cotización Enviada
  (tratado como competencia), UNs a las que aplica, quién clasifica.
- No se tocó el CRM (MCP de Zoho no conectó en esta sesión). Guía:
  `zoho/pipeline/guia-sandbox-probabilidad-por-fase.md`.
- 13-11 (cont.): Simón simplificó: **un solo campo de lista** "Probabilidad
  de Cierre" en Oportunidades con las 9 opciones (texto + %). Sin función,
  sin cambiar probabilidades de fase ni el campo estándar → no afecta el
  aviso al KAM. Guía reescrita (campo, pruebas, informe por opción, vista
  sin clasificar; opcional dependencia con Fase y obligatorio en Blueprint).

## 2026-11-13 — Límite de 50 caracteres en Nombre de Cliente

- Simón preguntó si se puede dejar "Nombre de Cliente" en máx. 50 caracteres.
- CRM: `Accounts.Account_Name` es estándar, largo 200, no editable. 93.658 clientes.
- Propuesta: regla de validación por función Deluge (error si > 50).
  Riesgos: clientes existentes con nombre largo quedarían obligados a
  acortarlo al editar; integraciones por API pueden no pasar por la regla.
  No aplicado. Doc: `zoho/config/propuesta-limite-50-caracteres-nombre-cliente.md`.
- 16-11: Simón está creando la regla él mismo en Zoho; se agregó paso a
  paso con las pantallas reales (tipo "Usando la función", "Verificar y
  guardar campo", nombre de función `validarLargoNombreCliente`) al mismo doc.
- 16-11 (cont.): Zoho no deja crear la regla por función: límite del plan = 3
  reglas de validación por función, ya usadas. Alternativas documentadas:
  sumar el chequeo a una regla por función existente en Clientes, Client
  Script onSave (Crear/Editar), o liberar un cupo.
- 16-11 (cont.): Las 3 reglas por función de Clientes son RUT, Teléfono y
  Celular. Se eligió sumar el chequeo al inicio de `SBvalidarRut` (regla RUT).
  Código guardado en `zoho/config/funciones/SBvalidarRut.deluge` (Simón lo pega en Zoho).
- 16-11 (cont.): Al guardar en Sandbox, error en línea del mensaje: en Deluge
  las comillas simples son fecha/hora, no texto → no se puede concatenar.
  Corregido a comillas dobles en `zoho/config/funciones/SBvalidarRut.deluge`.

## 2026-11-16 — Celular del vendedor vacío en plantilla de cotización Inamar

- Simón: en la plantilla `«Usuarios.Teléfono»` sale vacío.
- Causa: `Usuarios.*` = usuario que genera el documento, no el propietario.
  Lo generó Simon Tirapegui (sin teléfono) → también salió su correo en vez
  del de Luis Castañeda. Luis tiene el número en Móvil, no en Teléfono.
- Propuesta (no aplicada): campos `Celular Vendedor` / `Correo Vendedor`
  en Cotizaciones llenados por workflow desde el Owner. Doc:
  `zoho/config/caso-celular-vendedor-vacio-plantilla-cotizacion-inamar.md`.

## 2026-11-17 — ¿Quién ve el módulo Activos?

- Acceso al módulo (Producción): perfiles **Administrator** (5 usuarios) y
  **Vendedor** (41) = 46 usuarios activos de 161. El perfil Vendedor es
  mayoritariamente Rental/zonas; de Izaje solo Eduardo Carillo (PM Izaje) y
  Vanessa Ponce. **No lo ven**: Rodrigo Verdugo (Gerente Inamar Izaje,
  perfil Gerente), PM Izaje Miguel Alarcon, Juan Ortiz, Carlos Oliva,
  Gerardo Pizarro, Subgerentes Dieter Steinmeyer y Sebastian Toro, Jessica
  Valverde (todos perfil Responsable de Área). Los perfiles son compartidos
  entre UN → no se puede aislar Izaje solo por perfil. Opciones dadas:
  agregar perfiles Gerente/Responsable de Área (más gente ve), o crear
  perfil propio Izaje.

## 2026-11-17 — Notas privadas por UN (Clientes y Oportunidades)

- Simón pidió que las notas no las vean usuarios de otras UN (en Clientes y
  Oportunidades). En Zoho las notas heredan la visibilidad del registro
  padre; no hay nota privada.
- Oportunidades: se resuelve con Uso compartido de datos en Privado + roles
  por UN, sin reglas cruzadas.
- Clientes: se comparten entre UN → permisos no alcanzan. Propuesto módulo
  privado "Notas por UN" (Cliente, UN, Oportunidad, Nota) con reglas de uso
  compartido por UN, como lista relacionada en Clientes.
- El MCP no tiene permiso para leer Notas (NO_PERMISSION en COQL). No se
  tocó el CRM. Doc: `zoho/config/propuesta-notas-privadas-por-un.md`.

## 2026-11-17 — Responsable de Área: "Registro no accesible" en Tareas
- Simón reportó que un Responsable de Área "no tiene permisos para hacer
  tareas" (captura con "El Registro(s) no accesible(s)...").
- Revisé (solo lectura): el perfil Responsable de Área tiene acceso a Tareas
  y varios usuarios de ese perfil crean tareas normalmente (Rebolledo 60,
  Charlin 28, Taha 9 en el último mes). El error es de **visibilidad de una
  tarea puntual** (de otro propietario fuera de su jerarquía, o eliminada),
  no del perfil. Documentado en
  `zoho/config/caso-responsable-area-registro-no-accesible-tareas.md`.
  Pendiente: qué usuario y qué acción hizo.
- Actualización: el usuario es **Gonzalo Sanhueza** (rol IyF - Sub Gerente
  de Ventas). Causa encontrada: creó una tarea hoy y la asignó a **Carlos
  Charlin** (mismo rol = par, no subordinado); la tarea se crea bien, pero
  al guardar Zoho lo lleva al detalle y él no puede ver registros de un par
  → "Registro no accesible". Propuesta PENDIENTE DE OK: regla de uso
  compartido en Tareas entre el rol IyF - Sub Gerente de Ventas (opción
  acotada) o "Compartir datos con pares" en el rol (más amplia).

## 2026-11-17 — Ideas de mejora del CRM (con datos reales)
- Simón pidió ideas nuevas para mejorar el CRM. Consulté datos (solo lectura):
  8.402 oportunidades abiertas con cierre vencido, 1.861 sin monto, ~9.400
  cotizaciones abiertas sin movimiento 2+ meses, 99,6% de leads 2026 en
  "Estado Inicial", 47% de pérdidas por "Precio y condiciones", y fases de
  Cotización duplicadas con/sin tilde. 13 ideas priorizadas en
  `zoho/pipeline/ideas-mejora-crm-2026-11-17.md`. No se tocó el CRM.

## 2026-11-17 — Recordatorio de vencimiento para todas las UN (Opps + Cotizaciones)
- Simón creía que "Recordatorio Oportunidades" no funcionaba (panel de
  estadísticas en 0). Verificado en historial de oportunidades: SÍ funciona,
  última ejecución 2026-11-17 13:00. El panel no cuenta estos correos.
- Regla: basada en Fecha de cierre, solo UN Inamar Izaje, correo diario al
  propietario desde el día siguiente al cierre.
- Simón pidió extenderla a todas las UN y crear una igual para Cotizaciones,
  paso a paso. Paso 1 (diagnóstico + volumen por UN + fases de Cotización)
  en `zoho/pipeline/propuesta-recordatorio-oportunidades-y-cotizaciones-todas-un.md`.
  No se tocó el CRM.
- Revisados los avisos "por vencer" (antes del vencimiento): funcionan los de
  Construcción, Inamar Izaje y Vapor; Ferretek, Rental y parte de Maquinaria no
  reciben aviso. Detalle en la misma propuesta.

## 2026-11-18 — Nuevo flujo de clonación de cotizaciones (diagnóstico + propuesta)

- Simón pidió cómo funciona hoy la clonación, en qué fases, e ideas para un
  flujo nuevo. Revisado en el CRM (solo lectura):
  - Dos caminos: Cotizador/Creator (Construcción, Rental, Inamar) y Clonar
    nativo (MIV). 594 clones desde 01-05 (Const 321, Rental 105, II 94, IV 74).
  - La original nunca se cierra (versiones vivas en paralelo; "Recotizada"
    existe pero 0 usos en 2026). Construcción crea oportunidad nueva en la
    mayoría de los clones → oportunidades duplicadas abiertas (TECHINT,
    DUAL, SODIMAC, RITTER, VILICIC). Posibles dobles ganadas con mismo monto.
  - ID Cotizac. Original es texto (id CRM en Cotizador, código RQ en MIV).
- Propuesta: campo "Motivo de Clonación" (Nueva versión / Repetir venta /
  Otro cliente), función Deluge que pasa la original a Recotizada al crear
  el clon en la misma oportunidad, lookup de Cotización Original + N° de
  versión, y 10 ideas. No se tocó el CRM. Doc:
  `zoho/pipeline/propuesta-nuevo-flujo-clonacion-cotizacion.md`.
- 18-11 (cont.): Simón pide permitir clonar desde Cerrada Ganada (mismo
  negocio, otro mes) y definir en qué fases se puede clonar. Muestra de 150
  clones: hoy se clona desde cualquier fase (Creada 37%, Ganada 27%, Perdida
  15%, Aprobada 9%, Enviada 7%…). Hallazgo: Inamar Izaje clona y marca la
  original como Cerrada Perdida minutos después → % de pérdida inflado.
  Agregada al doc la matriz de fases (bloquear Pendiente de Aprobación,
  fases de paso a OV/ERP y Recotizada), el flujo "Repetir venta (nuevo
  período)" desde Ganada y Client Script MIV con perfiles + fases.
- 18-11 (cont.): Simón pidió el punto de partida por UN. Agregada sección
  1-bis al doc: Construcción 321 clones (Cotizador, oportunidad nueva,
  cadenas "guardar como", 46% clones en Creada); Rental 105 (misma opp,
  varias versiones aprobadas a la vez); Inamar Izaje 94 (misma opp, cierra
  original como Perdida a mano); Inamar Vapor 74 = 41% de sus cotizaciones
  (Clonar nativo, ID original con código ERP, 93% Enviada); Ferretek,
  Agroforestal, I&F y Maktotal no clonan.
- 18-11 (cont.): Simón aclara que el clonado oficial es el botón "Clonar
  Cotización" → Cotizador (Creator), no el Clonar nativo. Doc ajustado:
  tabla de qué parte va en el Cotizador (proveedor: motivo, oportunidad,
  aprobaciones, precios) y qué en el CRM (bloqueo por fase antes de abrir
  el Cotizador, Recotizada, informes). Pendiente: captura de la config del
  botón y decidir si Vapor (hoy clona nativo, sin ID Creator) pasa al
  Cotizador o mantiene el nativo con validación de fase.
- 18-11 (cont.): Captura del botón "Clonar Cotización": acción = Función
  "SB Clonar Cotizacion" (En registro, Detalles, diseño Estándar, varios
  perfiles). → El bloqueo por fase se puede hacer en el CRM agregando una
  validación al inicio de esa función (bloque Deluge en el doc). Pedido a
  Simón el código actual de la función. Vapor: Simón elige camino (b),
  Clonar nativo + Client Script con validación de fase.
- 18-11 (cont.): Simón pide incluir **Editar** además de Clonar. Agregada
  sección 3-ter: regla "si el cliente no la ha recibido → Editar; si ya la
  recibió o está cerrada → Clonar", matriz combinada por fase, bloques de
  validación para las funciones de los botones Clonar y Editar, Client
  Script de Editar para Vapor y tabla de pruebas. Resuelve la decisión #1
  de la re-aprobación (Enviada no se edita). Pendiente: captura del botón
  "Editar Cotización", código de las funciones, bloquear vs avisar al
  clonar en Creada/Aprobada/Rechazada, Vapor en Actualización de oferta.
- 18-11 (cont.): Simón entregó el código real de los botones. "Editar
  Cotización" = función EditarCotizacion (edita solo Creada, Pendiente de
  revisión, Sin Stock; Enviada solo con producto ficticio; mensaje de
  Pendiente de Aprobación nunca se mostraba). "Clonar Cotización" = función
  SBclonarCotizacion (permite Creada, Aprobada, Rechazada, Enviada, Ganada,
  Perdida, Lista para Clonar). Respaldos *.actual.deluge y propuestas
  EditarCotizacion.deluge / SBclonarCotizacion.deluge en
  zoho/config/funciones/ (con interruptores permitirEditarAprobadas y
  permitirClonarEnFasesDeEdicion). Fases sin tilde = solo Ferretek (ERP).
- 18-11 (cont.): Simón quiere probar primero clonar una Cerrada Ganada → clon
  en Creada y aprobación si cumple. Revisado: el botón ya lo permite y la
  aprobación ya se dispara al crear el clon (COT-REN-6359 entró solo a "UN
  Rental - Aprobación Venta"). En Construcción la casilla Descuento Monto
  Mínimo no dispara aprobación (cientos marcadas sin aprobar) → probar con
  Rental o Inamar Izaje. Guía: zoho/pipeline/guia-sandbox-clonar-cerrada-ganada.md
  (ojo: el clon queda en la oportunidad ya ganada).
- 18-11 (cont.): Simón define que el clon debe tener **oportunidad nueva**
  (puede ser para otro cliente) y un aviso de que el cliente nuevo necesita
  contacto, sucursal/obra y forma de pago. Hecho: función
  `cotizacion_clonCrearOportunidad` (regla al crear con ID Cotizac. Original;
  crea opp nueva si la del clon está cerrada, es de otro cliente, no existe
  o es la misma de una original Ganada/Perdida; deja nota) y mensaje
  informativo en `SBclonarCotizacion.deluge`. Guía Sandbox ampliada con
  configuración y Prueba C (otro cliente). Dato: opps de Rental/Izaje las
  crea el vendedor a mano; las de Construcción, el Cotizador. Validar si
  existe regla que numere oportunidades (nombre provisorio "CLON COT-…").

## 2026-11-19 — Paso 1 en Sandbox: clonar Cerrada Ganada (mismo cliente u otro)

- Simón acota: primero solo en Sandbox, solo clonar desde Cerrada Ganada
  (mismo cliente u otro nuevo). Hecho: `SBclonarCotizacion.paso1.deluge`
  (idéntica a la vigente + aviso solo en Cerrada Ganada) y
  `cotizacion_clonCrearOportunidad` con `soloDesdeGanada = true` (solo actúa
  si la original es Ganada). Guía reescrita para el Paso 1 con pruebas A–D
  (mismo cliente con/sin aprobación, otro cliente con/sin datos) y cómo
  volver atrás: `zoho/pipeline/guia-sandbox-clonar-cerrada-ganada.md`.
  Editar, Recotizada, bloqueos por fase y Vapor quedan para después.
- 19-11 (cont.): En Sandbox el aviso del botón Clonar duraba segundos sin
  dejar pulsar Aceptar (openUrl "parent window" reemplaza la página). v2 de
  `SBclonarCotizacion.paso1.deluge`: en Cerrada Ganada abre el Cotizador en
  pestaña nueva ("new window") y el aviso queda en el CRM; demás fases igual.
- 19-11 (cont.): Simón quiere el aviso ANTES de pulsar Clonar. Propuesto:
  Client Script onLoad en página de detalle de Cotizaciones que muestra el
  aviso si la fase es Cerrada Ganada (showMessage; showAlert si debe quedar
  fijo) + opcional descripción del botón. Agregado a la guía del Paso 1.
- 19-11 (cont.): Simón pide disclaimer Sí/No antes de ir al Cotizador. La
  función Deluge del botón no puede confirmar; propuesto Client Script de
  botón con showConfirmation + $Client.openURL
  (`zoho/config/funciones/ClonarCotizacion.clientscript.paso1.js`), a validar.
  Pendiente: captura de Simón para ver si su Zoho permite Client Script en
  botones. Fallback: showAlert al abrir Ganada + aviso post-clic.
- 19-11 (cont.): Captura de Simón: Client Script NO tiene "Evento de botón"
  → disclaimer Sí/No en el botón descartado. Se usa aviso fijo (showAlert)
  onLoad en Página de detalles de Cotizaciones cuando la fase es Cerrada
  Ganada. Alternativa de doble clic anotada pero no recomendada.
- 19-11 (cont.): Simón prefiere un botón NUEVO de prueba sin tocar el
  actual. Armado widget `zoho/config/widgets/clonar-cotizacion-prueba/`
  (widget.html + .zip + LEEME con paso a paso): botón "Clonar Cotización
  (prueba)" → acción Widget; en Cerrada Ganada muestra disclaimer con
  Sí/No y abre el Cotizador (desarrollo) en pestaña nueva; replica las fases
  permitidas de SB Clonar Cotizacion. Perfil solo Administrador para pruebas.
  Pendiente: confirmar que "Definir acción" ofrece Widget.
- 19-11 (cont.): Simón creó el botón "Clonar Cotización (prueba)" con
  "Abrir un widget" (opción existe). Al pulsarlo: "Page Not Found" → la
  Página de índice no coincide con el archivo. Entregado
  `clonar-cotizacion-prueba-v2.zip` (página como widget.html, index.html,
  app/widget.html, app/index.html). Pendiente: reemplazar el archivo en el
  widget y revisar la Página de índice.
- 19-11 (cont.): Widget v2 funcionando en Sandbox: el botón de prueba muestra
  el disclaimer Sí/No en COT-CONST-999999-0164 (Cerrada Ganada). Entregada
  lista de 24 pruebas: `zoho/pipeline/checklist-pruebas-clonar-ganada-sandbox.md`.
- 19-11 (cont.): La oportunidad del clon quedó "CLON COT-CONST-999999-0165".
  Causa: el correlativo lo pone la regla "SB Completar Nro Oportunidad" al
  crear (renombra cualquier nombre inicial, ej. "OP-REN" o "-5351", a
  AAMMDD-OP-UN-...-NNNNNN y llena Nro_de_Oportunidad), pero createRecord en
  Deluge no dispara reglas por defecto. Arreglo: createRecord con
  {"trigger":{"workflow"}} y nombre inicial "OP". Ojo: también correrán los
  demás avisos de creación de oportunidades (ej. "Aviso oportunidad RENTAL").
- 20-11: Al clonar cotizaciones Rental en Sandbox, el Cotizador de desarrollo
  falla: "Error in executing On Add - On Load script — Comparison of non
  numeric expression is not supported Line:(445)". Repetido con 2 Rental;
  Construcción funcionó. Es código del Cotizador (proveedor), no del botón.
  Borrador de mail: `zoho/pipeline/mail-proveedor-error-clonar-rental-sandbox.md`.
  Pendiente: confirmar si el botón original da el mismo error; seguir pruebas
  de aprobación con Inamar Izaje.
- 20-11 (cont.): Prueba Sandbox con Inamar Izaje: el clon de una Cerrada
  Ganada entró solo a aprobación (prueba 17 OK). Pendiente que Simón confirme
  oportunidad nueva con correlativo, nota, original sigue Ganada, y N° de clon.
  Prueba 14 (Rental) bloqueada por el error del Cotizador.
- 20-11 (cont.): Simón pasó el código del flujo Creator "Cargar Datos
  Clonación" (Generar Cotizaciones, On Add - On Load). Causa del error Rental:
  en el bloque Rental `productoRental.Desc_Adicional=...` está comentada y luego
  se compara `Desc_Adicional > 0` (nulo) → falla cuando cambió el precio de
  lista. Fix propuesto con ifnull en 2 líneas (Desc_Adicional y Descuento).
  Observado: el clon recalcula precios a lista vigente; en Rental el importe
  no considera Cant_D_as. Mail al proveedor actualizado con diagnóstico.

## 2026-11-24 — Botón original "Clonar Cotización" abre el Cotizador en Ganada

- En Sandbox, el botón original abre el Cotizador al clonar una Cerrada
  Ganada; Simón espera que diga "no se puede clonar" (las Ganadas solo por el
  botón nuevo con aviso Sí/No). Causa: la función SB Clonar Cotizacion
  (vigente y Paso 1 v2) incluye Cerrada Ganada en las fases permitidas.
- v3 de `zoho/config/funciones/SBclonarCotizacion.paso1.deluge`: en Cerrada
  Ganada no abre el Cotizador y avisa que use "Clonar Cotización (prueba)";
  demás fases sin cambio. Pendiente: Simón la pega en Sandbox y prueba.

## 2026-11-24 — Listado de cotizaciones con mano de obra (0MANO-OBRA)

- Simón pidió las cotizaciones que tienen el código 0MANO-OBRA en Artículos
  presupuestados. Consulta al CRM (solo lectura): 48 cotizaciones, 72 líneas.
  Reporte en `zoho/reportes/cotizaciones-con-0MANO-OBRA-2026-11-24.md`.

## 2026-11-24 — Aviso SSTT no se activa con MANO DE OBRA

- Simón preguntó por qué la función SBvalidarCierreCotizacionSSTT no avisa
  cuando se cotiza 0MANO-OBRA. El producto sí tiene Línea "SSTT FICTICIA"
  (cumple la condición), pero ninguna cotización tiene Notificar_SSTT = true
  y en el historial de la COT-II10029-3110 la función nunca aparece → ninguna
  regla activa la llama. Diagnóstico y propuesta en
  `zoho/config/caso-aviso-sstt-mano-de-obra-no-se-activa.md` (pendiente OK).
  Captura de Simón: el argumento id de la función está sin asignar → confirma
  que no está asociada a ninguna regla. La regla existente "Enviar Notificación
  SSTT" es solo el paso 2 (correo a Gerardo Pizarro al marcarse la casilla);
  falta la regla que llama a la función. Código v2 propuesto (null-safe).

## 2026-11-24 — Dónde ver "Aprobación Descuento" y "Rental - superó Porcentaje Descuento"

- Simón preguntó cómo ver esas dos condiciones (de una regla Rental, Zona Sur).
  Son casillas de Cotizaciones (`Aprobaci_n_Descuento`,
  `Rental_super_Porcentaje_Descuento`) que están en la sección "Ocultar" del
  layout Standard → no se ven en la ficha. Se pueden ver con una vista/filtro
  de lista o un informe de Cotizaciones. Consulta de solo lectura: muchas
  COT-REN tienen ambas marcadas (todas las zonas).
- Seguimiento: ¿qué función las marca? Historial de COT-REN-6893 (solo
  lectura): ninguna función ni regla del CRM. Ambas vienen del Cotizador
  (app Creator) vía API, usuario "Infraestructura Emaresa": "Rental - superó
  Porcentaje Descuento" llega ya marcada al crear la cotización, y
  "Aprobación Descuento" pasa de false a true por API 1 segundo después
  (fuente crm_api, sin regla asociada). Con eso se dispara el proceso de
  aprobación "UN Rental - Arriendo - 1° Aprobación Dto por Item" (jefe de
  zona). El cálculo está en el código del Cotizador (Creator), no en el CRM.
- Simón encontró en el Cotizador (Creator) un registro de configuración
  "Funcionalidades Cotizador" = "Requiere Aprobación de Descuento", UN Rental,
  Activo, ID CRM 5404724000033414745, Porcentaje Descuento 15, Porcentaje
  Descuento inicial 5, Cant. días 0. Lectura: los umbrales NO están fijos en
  código, se cambian editando ese registro. Hipótesis (calza con casos
  reales: COT-REN-3001 ~10% → solo jefe de zona; COT-REN-3005 ~25% → superó):
  sobre 5% marca "Aprobación Descuento"; sobre 15% marca "Rental - superó
  Porcentaje Descuento" (aviso al Gerente). Pendiente confirmar el 5% con un
  caso entre 0 y 5%.
- Simón pidió nueva escala Rental: 0-5% vendedor, 5-10% jefe zonal, 11-15%
  subgerente ventas, 16%+ gerente unidad. Verificado con 60 COT-REN: el %
  del Cotizador = Descuento Total de Productos ÷ Subtotal sin descuento
  (>5% marca Aprobación, >15% marca Superó; 5% y 15% exactos no cruzan).
  Propuesta: campo fórmula "% Descuento Cotización" para el corte 10% +
  nueva regla Subgerente en el proceso "UN Rental - Arriendo". Documento:
  `zoho/pipeline/propuesta-rental-aprobacion-descuento-4-tramos.md`.
  Pendiente: directo vs escalonado, nombres Subgerente/Gerente Unidad, OK.
- Simón confirmó tramos 6-10 Jefe Zonal, 11-15 Subgerente, 16+ Gerente
  Unidad, y prefiere hacer el corte del 10% en el Cotizador (opción B en la
  propuesta): nuevo % en la config de Creator + casilla nueva en CRM +
  cambio en el código del Cotizador + reglas del proceso en CRM. Pendiente:
  código del Cotizador donde marca Rental_super_Porcentaje_Descuento.
- Simón no encuentra el código del Cotizador. Confirmó: cada tramo aprueba
  solo; Subgerente = Mauricio Correa (rol CRM "Coordinador Rental"),
  Gerente Unidad = Andrés Salah (Gerente Rental); correo de aviso por tramo.
  Propuesta actualizada con aprobadores y reglas de aviso, y correo al
  proveedor en `zoho/pipeline/mail-proveedor-corte-10-descuento-rental.md`.
- Simón no tiene permisos de edición en Creator. Hallazgo: la configuración
  del Cotizador se administra en el CRM, módulo "Func Cotizador por UN",
  registro IDFUNC-59 (Rental, 5% / 15%), y se sincroniza a Creator al
  guardar. Cambiar 5/15 = editar ese registro en el CRM. El corte 10%
  igual necesita al proveedor (campo nuevo + lectura en código Creator).
- Simón eligió hacerlo él mismo primero en Sandbox (opción solo CRM). Guía
  paso a paso: `zoho/pipeline/guia-sandbox-descuento-rental-4-tramos.md`.
- Simón tiene admin en el Creator de Sandbox y encontró el script por línea
  del subformulario (Descuento del ítem): marca Aprobaci_n_Descuento si el
  descuento DEL ÍTEM > Porcentaje_Descuento_inicial (solo Arriendo). Cada
  línea pisa la casilla (manda la última editada). La marca del 15% no está
  ahí; falta encontrarla. Guardado en
  `zoho/config/creator/cotizador-subform-descuento-on-user-input.deluge`.
- No se encontró en Creator dónde marca "superó 15%". Simón pidió hacerlo en
  el CRM Sandbox → guía v2: los 3 tramos con el campo fórmula "% Descuento
  Cotización" (≤10 / >10 y ≤15 / >15), Aprobación Descuento como puerta de
  entrada, sin usar la casilla "superó".
- Guía Sandbox v3 detallada (paso a paso con rutas de menú, respaldo previo,
  pruebas y paso a Producción) a pedido de Simón.
- 25-11: Simón preguntó por qué COT-CONST-5017 (VEOLIA, Construcción,
  geomembrana a USD 1,10 vs lista CLP 2.534) no pasó por precio mínimo.
  Revisado historial: la casilla Aprobación Descuento Monto Mínimo SÍ se
  marcó al crear, pero no existe proceso de aprobación para UN Construcción
  y el Blueprint no lo exige → pasó directo a Cerrada Ganada. Desde 01-09:
  118 ganadas de Construcción con la marca sin aprobar (683 creadas).
  Caso y opciones (proceso de aprobación Construcción + candado en
  Blueprint) en zoho/pipeline/caso-cot-const-5017-precio-minimo-sin-aprobacion.md.
  Sin cambios en el CRM, pendiente de OK.
- 25-11: Simón preguntó por qué la reunión de prueba de David (24-11) llegó
  a Outlook y la suya no. Comparadas: la de David tenía participante
  (Simón, con correo) e invitación enviada; la de Simón ("Prueba") no tenía
  participantes ni invitación → el CRM no mandó nada. Ambas con Teams
  generado desde la misma cuenta Microsoft. Caso y solución en
  zoho/config/caso-reunion-crm-no-llega-a-outlook.md. Sin cambios en el CRM.
- 25-11 (cont.): Segunda prueba de Simón (reunión 5404724000639541232) ya
  tiene a David como participante e invitación enviada, igual que la de
  David. Pendiente confirmar que le llegó a David a Outlook.
- 25-11 (cont.): Simón quiere que las reuniones le aparezcan en su Outlook
  como dueño → guía de sincronización de calendario CRM↔Office 365 agregada
  al caso. Se activa por usuario desde su sesión (no por API).
- 25-11 (cont.): Captura de Simón: en Configuración no hay "Calendario" en
  Configuración personal. Guía corregida → Configuración → Marketplace →
  Microsoft (o módulo Calendario → engranaje → Sincronización).
- 25-11 (cont.): Simón no tiene módulo Calendario visible. Siguiente intento:
  ícono de calendario en la barra superior / vista Calendario dentro de
  Actividades/Reuniones, o Configuración → Marketplace → Microsoft.
  Pendiente captura de Marketplace → Microsoft.
- 25-11 (cont.): David y Simón tienen el mismo perfil, rol y zona horaria.
  Hipótesis: la integración Teams del CRM está conectada con la cuenta
  Microsoft de David (todas las reuniones tienen el mismo organizador Oid
  4f2d1210…), por eso a David le aparecen siempre en Outlook. Prueba: ver
  si la "Prueba" de Simón del 24-11 (sin participantes) aparece en el Outlook
  de David.
- 25-11 (cont.): Prueba negativa: la reunión de Simón no aparece en Outlook
  de David → descartada la hipótesis de la cuenta Teams. Conclusión: David
  tiene activa la sincronización de calendario en su usuario y Simón no.
  Siguiente: que David muestre su ruta en el menú.
- 25-11 (cont.): Simón encontró y activó la sincronización: Configuración →
  Marketplace → Microsoft → Office 365 → Reuniones. Bidireccional, calendario
  "Zoho CRM Calendar - Emaresa" (calendario aparte en Outlook, no el
  principal). Guía actualizada con la ruta real.
- 25-11 (cont.): Funcionó: la Prueba de Simón (editada a 26-11 13:00)
  apareció en su Outlook. Preguntó cómo ver los dos calendarios en uno →
  desactivar "Vista dividida" / modo superpuesto.
- 26-11: Simón preguntó por qué COT-CONST-384-4857 (USD) tiene valores errados
  en la conversión. Causa: `Exchange_Rate` (tasa Zoho, usada para convertir a
  CLP) quedó congelada en 996,68 del día de creación (18-11), mientras el
  Cotizador re-editó el 26-11 con `Cotización de Moneda` 1.044,08 → CRM
  subvalora en CLP ~4,5 % ($587.094 vs $615.015). 17 cotizaciones USD
  desfasadas desde 01-10 (7 Cerradas Ganadas). Posible redondeo a entero de
  precios USD (sin confirmar, sin permiso a listas de precios). Caso y
  propuesta en zoho/pipeline/caso-cot-const-4857-tipo-cambio-usd-desfasado.md.
  Sin cambios en el CRM, pendiente de OK.
- 26-11: Simón preguntó cómo hacer que al cambiar la tasa se actualice solo el
  total. Propuse función Deluge + regla de flujo en Cotizaciones (crear/editar,
  Moneda ≠ CLP) que pone Exchange_Rate = 1/Cotización de Moneda. Código en
  zoho/config/funciones/SBactualizarTasaCambioCotizacion.deluge y guía en
  zoho/pipeline/guia-sandbox-tasa-cambio-automatica-cotizaciones.md.
  Pendiente: Simón la prueba en Sandbox.
- 26-11: Simón eligió que al cambiar el dólar se **recalculen los precios USD**.
  Propuesta: campo nuevo "Tasa Usada en Precios" + función
  SBrecalcularPreciosUSDCotizacion (escala montos de líneas por dólar viejo ÷
  nuevo, solo si el cambio no viene del Cotizador/Infraestructura, no toca
  Cerradas ni CLP, sincroniza Exchange_Rate, trigger workflow para importe de
  Oportunidad). Guía en zoho/pipeline/guia-sandbox-recalcular-precios-usd-cotizaciones.md.
  Reemplaza la función anterior. Pendiente: Simón crea el campo y prueba en Sandbox.
- 26-11: Simón prueba función nueva de **expedidos** y no se dispara con la
  transición "Marcar Sin Stock". Historial: la transición corrió 3 veces pero
  la fase "sigue sin modificar" (la cotización ya estaba en Sin Stock
  suficiente; transición común que incluye su propio destino como origen) y
  no aparece ninguna llamada a función desde Blueprint. Causa probable:
  función colgada de regla por cambio de fase (no corre si la fase no cambia)
  o no conectada a "Después" de la transición. Doc:
  zoho/pipeline/caso-expedidos-marcar-sin-stock-no-dispara.md.
- 26-11 (cont.): Simón aclara que espera ver las **opciones de expedido en la
  ventana de "Marcar Sin Stock"** (campos "Durante"). No hay campos de
  expedido en Cotizaciones de producción → se arma en Sandbox. Checklist
  agregado al doc del caso: Blueprint publicado, campos en el diseño,
  permisos de campo, transición correcta, condicionales.
- 26-11 (cont.): Capturas del Blueprint en Sandbox: la pestaña **Durante de
  "Marcar Sin Stock" está vacía** (causa de que no salgan las opciones de
  expedido) y la transición es un bucle sobre Sin Stock suficiente (por eso
  la fase no cambia). Pasos agregados al doc del caso. Pendiente: definir con
  Simón qué campos/opciones de expedido van en la ventana.
- 26-11 (cont.): Prueba COT-CONST-999999-0174: el sistema la deja en Sin
  Stock y el botón "Marcar Sin Stock" sí aparece, pero corre directo (Durante
  vacío). Se corrige la recomendación: el bucle puede quedar; falta poner
  campos en Durante y la función de expedidos en Después.

## 2026-11-27 — Néstor Mendoza solo ve Posibles clientes de Maktotal (quiere todo IyF)
- Néstor tiene ahora rol **Jefe de Ecommerce**; bajo él cuelga Asistente
  Ecommerce (usuario Maktotal) → por jerarquía solo ve esos 146 leads.
  Posibles clientes es privado: el rol no le da los de otras ramas.
- Leads con UN = Industria y Ferretería: 632 (León 162, Maktotal 146,
  Cartagena 69, García 54, Lagos 44, Villalobos 43, Infraestructura 34,
  Torres 32, Vergara 28, Castillo 20).
- Recomendado: regla de uso compartido **por criterio** en Posibles clientes
  (UN = Industria y Ferretería → rol Jefe de Ecommerce o grupo solo-Néstor,
  ya que Teobaldo Díaz tiene el mismo rol). Doc:
  zoho/config/propuesta-nestor-ver-posibles-clientes-iyf.md. Lo aplica Simón;
  no se tocó el CRM.

## 2026-12-01 — Por qué COT-II10004-3141 generó dos OV

- Simón preguntó por qué la cotización 20261124-COT-II10004-3141 (Inamar
  Izaje) creó dos Órdenes de Venta.
- Revisé historial: una sola transición "Confirmar Cotización Izaje" y una
  sola ejecución de "SB Convertir Orden de Venta x Linea Negocio". La función
  crea **una OV por Línea de Negocio**: el carro portacable es línea 0002 y el
  transformador línea 0003 → 2 OV, cada una con su producto, suman el total
  exacto y ambas llegaron OK al ERP. No es duplicado, no hay que tocar nada.
- Detalle en `zoho/pipeline/caso-cot-ii10004-3141-dos-ov-por-linea-negocio.md`
  (incluye idea de mejora: poner la línea en el nombre de la OV).
- Seguimiento: Simón preguntó por qué "no siempre" pasa. Verifiqué 983
  cotizaciones con OV desde sep-2026: solo **Inamar Izaje** se divide en
  varias OV (24 casos); las demás UN siempre generan 1. En Inamar, las
  cotizaciones con varios productos y una sola OV tenían todos los productos
  de la misma línea. Regla confirmada: Inamar + líneas distintas → 1 OV por línea.
- Verificación completa: en Inamar, 317/317 cotizaciones cumplen N líneas
  distintas = N OV (sin excepciones). En otras UN (IyF, AyF) hay cotizaciones
  con líneas mezcladas que generaron 1 sola OV → la división es solo de Inamar.
- Historial completo (todo el CRM): solo Inamar se divide; 53 de 797
  cotizaciones Inamar con OV generaron varias OV (desde ene-2026). 3 casos con
  una sola línea hoy se explican por productos nuevos que al confirmar tenían
  línea 0004/S/I y después se corrigieron. Reporte en
  `zoho/reportes/historial-cotizaciones-inamar-varias-ov.md`.
- Simón: "las OV de la 3141 no llegan". Ambas OV recibieron respuesta OK del
  ERP. Pero en Inamar las 851 OV desde cotización están en "Creada" sin Nro
  ERP (el ERP nunca actualiza la OV; los pedidos vuelven como OV "CLIENTE"
  aparte). No hay pedido de vuelta para este cliente. Hay que revisarlo del
  lado ERP/proveedor; hipótesis: mismo nombre de OV en las dos. Detalle en el caso.

## 2026-12-01 — Tutorial PDF: flujo de expedidos en Cotizaciones
- Simón pidió un paso a paso en PDF para terminar el flujo de expedidos.
- Creado `zoho/tutoriales/Tutorial-Flujo-Expedidos-Cotizaciones.pdf` (5 págs.)
  con sus 3 capturas (COT-CONST-1111-5155 Creada/Enviada y COT-CONST-1111-5150
  Sin Stock suficiente), guardadas en `zoho/tutoriales/img/expedidos-*.png`.
- Flujo documentado: Creada (Confirmar Envío de Cotización) → Enviada (Validar
  Cotización) → Pendiente de revisión / Sin Stock suficiente → elegir
  "Enviar diferencia por Expedido" (pedido por lo disponible + faltante al ERP
  como expedido) o "No Enviar diferencia por Expedido" (se edita a lo
  disponible y sale normal) → Lista para Confirmar → confirmar y validar
  direcciones → Cerrada Ganada + OV al ERP. Ejemplo: cotiza 10, stock 5.
- Los nombres exactos de los botones después de Lista para Confirmar no
  salían en las capturas; se describieron de forma genérica.

## 2026-12-01 — Oportunidad vuelve a "Cotización Enviada" al enviar la clonada

- Pedido: con la Oportunidad en "Actualización de oferta", al enviar la
  cotización clonada la Oportunidad debe volver a "Cotización Enviada".
- Respuesta: ya lo hace la regla "SB Actualizar Fase de Oportunidad según
  Cotización" (la clonada mantiene la Oportunidad). Indicado cómo probar
  en Sandbox y qué revisar si no se mueve. Opcional propuesto: mover la
  Oportunidad a "Actualización de oferta" desde el "Después" de la
  transición de Cotizaciones. Detalle en la guía de la fase.
- 01-12: Simón pidió hacer la prueba completa; entregado guion de 5 pasos
  (en la guía de la fase). Pendiente resultado.
- 01-12 (cont.): Simón pidió usar capturas nuevas (COT-CONST-1111-5161, con
  recuadros/flechas rojas) y acortar el texto. PDF rehecho en 3 páginas: 4
  pasos con 1-2 líneas cada uno + tabla corta de las dos opciones. Botón
  confirmado en Lista para Confirmar: **Validar Dirección de Facturación**.
  Capturas viejas reemplazadas por `zoho/tutoriales/img/expedidos-{1..4}-*.png`.
- 01-12: Prueba: la Oportunidad no se movió al pasar la original a
  Actualización de oferta (no había regla). Simón lo quiere automático:
  entregada regla de flujo en Cotizaciones con actualización de campo en
  Oportunidades (Fase = Actualización de oferta).

## 2026-12-01 — Oportunidad 260908-OP-MIV-000285 atrapada en "Actualización oferta"

- Simón pidió pasar la Oportunidad 5404724000605489103 (Codelco, MIV) de
  "Actualización oferta" a "Cotización Enviada".
- En Producción el Blueprint, desde "Actualización oferta", solo ofrece
  Ganar / Perder / Generar Cotización / Declinar: **falta la salida a
  Cotización Enviada** (sí estaba prevista en la guía de Sandbox).
- Intento por API (updateRecord Stage) → `RECORD_IN_BLUEPRINT`: la API
  tampoco permite cambiar la Fase de un registro en Blueprint. No se cambió nada.
- Camino real: agregar en Producción la transición "Actualización oferta →
  Cotización Enviada" (criterio UN = Inamar Vapor). Pendiente OK de Simón.
- 01-12 (cont.): Simón pidió una "transición maestra" para volver a Creada
  solo para administradores. Propuesta + pasos en
  `zoho/pipeline/propuesta-transicion-maestra-volver-a-creada.md`
  (transición común, propietarios = perfil Administrador, nota obligatoria).
- 01-12 (cont.): Captura del Blueprint de Oportunidades en Producción
  ("Gestión de Oportunidades"). La "C" en una transición = **transición
  común**. Comunes hoy: Actualización oferta, Generar Cotización, Ganar
  Oportunidad, Ganar Oportunidad F…, Perder Oportunidad, Declinar
  Oportunidad. **Corrección**: "Generar Cotización" va de Necesita Análisis
  → **Cotización Enviada** (no Creada → Necesita Análisis; esa es la
  transición "Necesita Análisis"). Por ser común aparece en "Actualización
  oferta" y sirve para devolver la Oportunidad a Cotización Enviada.

## 2026-12-02 — Comunas y Ciudades faltantes en listas

- Reporte: faltan comunas y ciudades en las listas. Todos los campos
  Comuna/Ciudad (Accounts, Contacts, Leads, Deals, Quotes, Sales_Orders)
  usan las listas globales `Comunas` (430 valores) y `Ciudad` (103).
- Contra las 346 comunas oficiales: a Comunas le faltan 2 (Paihuano —
  existe mal escrita "Paiguano" — y Ránquil con tilde); a Ciudad le faltan
  246 (se agregan todas las comunas salvo 5 cuya ciudad ya existe con otro
  nombre: Santiago de Chile, Puerto Aysén, Puerto Natales, Hanga Roa,
  Puerto Williams).
- El MCP no permite editar listas globales: se dejaron listas para pegar
  ("Agregar opciones en masa") en `zoho/config/listas-comunas-ciudades/`.
  Pendiente: Simón las carga en Zoho. Limpieza de duplicados sin tilde y
  "Opción 1/2" propuesta, no aplicada.
- 02-12 (cont.): Consulta por "Bulnes" (comuna/ciudad de Ñuble): ya está en
  Comunas, faltaba en Ciudad (incluida en la lista a agregar). Simón pidió
  listas completas para copiar/pegar: `TODAS-las-comunas.txt` (346
  oficiales) y `TODAS-las-ciudades.txt` (347 = actuales válidas + 246
  nuevas), en la misma carpeta.
- 02-12 (cont.): Entregado paso a paso de carga; ruta correcta es Módulos y campos → Conjuntos globales (corregido en README).

## 2026-12-02 — Cadencias: explicación y dónde usarlas

- Simón pidió explicar la configuración de Cadencias, cómo usarlas y qué
  de lo ya hecho sirve. Guía en `zoho/pipeline/guia-cadencias-zoho-crm.md`:
  qué son vs. reglas de flujo, las 4 partes (vista de origen, pasos según
  apertura/respuesta, des-inscripción, horario), y mapeo con lo existente
  (fases de Opps, Actualización de oferta, Probabilidad de Cierre,
  Segmentos, Motivo de Pérdida, Leads en Estado Inicial, Rental).
- Cuidado clave: no apuntar a vistas con miles de registros vencidos;
  piloto con una UN y registros desde la fecha de activación. Cotizaciones
  no admite cadencias → se sigue vía Oportunidad. No se tocó el CRM.

## 2026-12-02 — Cadencia para Posibles clientes IyF (propuesta)

- Simón quiere partir con cadencias en Posibles clientes de Industria y
  Ferretería, **solo como aviso a los usuarios (vendedores), no a clientes**
  → solo pasos de Tarea/Llamada al propietario, sin correos.
- Datos (solo lectura): 685 leads IyF, todos de WooCommerce Krafter/Luster,
  ~200/mes; 539 en Cotización Enviada, 131 en Estado Inicial. 29 de los
  Estado Inicial asignados al usuario "Maktotal" (Asistente Ecommerce).
  Hay duplicados por doble envío de formulario.
- Propuesta: Cadencia 1 "Primer contacto web" (Estado Inicial: tareas día
  0/1/3/5) y opcional Cadencia 2 (Cotización Enviada). Escalamiento al jefe
  vía regla aparte. En `zoho/pipeline/propuesta-cadencia-posibles-clientes-iyf.md`.
  Pendiente OK y decisiones (Maktotal, jefe, plazos). No se tocó el CRM.
- 02-12 (cont.): Simón aclara que un flujo ya asigna los leads a usuarios
  y ellos los trabajan; la cadencia va encima (tareas al propietario
  asignado). No es Regla de asignación de Zoho (solo existe la de Inamar
  Vapor). Vista con Propietario ≠ Emaresa para inscribir solo asignados.
  Usuario "Maktotal" recibió ~137 leads IyF en noviembre.
- 03-12: Simón mostró el panel de una transición común en el editor
  (casilla "Transición común", "Incluir todos los estados", propietarios =
  usuarios/grupos/portales/roles, sin perfiles). Guía de "Volver a Creada"
  actualizada con estos nombres reales.
- 03-12: Simón pidió guion de prueba de "clonar desde Actualización de
  oferta → enviar la copia → Oportunidad vuelve a Cotización Enviada".
  Entregado (prerrequisitos + 4 pasos + qué revisar si falla). Aclarado
  que el cambio ocurre al **enviar** la copia, no al crearla.

## 2026-12-09 — COT-II10022-3291 en aprobación sin descuento

- Simón preguntó por qué la COT-II10022-3291 (Armada, Inamar Izaje, USD) está
  en Pendiente de Aprobación sin descuento. La marca era `Aprobación Descuento
  Monto Mínimo`, puesta por el Cotizador. Precio USD 50 (≈ CLP 51.795) vs
  mínimo CLP 48.500: está sobre el mínimo, pero el Cotizador compara USD
  contra CLP sin convertir. Mismo error en COT-II10022-2584. Documentado en
  `zoho/pipeline/caso-cot-ii10022-3291-aprobacion-precio-minimo-usd.md`
  (arreglo pendiente con proveedor del Cotizador). Sin cambios en el CRM.

## 2026-12-09

- Simón preguntó qué tan difícil es crear **una UN nueva con todos sus derivados**
  (Sandbox primero, después Producción). Revisé en vivo: hoy hay 11 UN y **13 módulos**
  que apuntan a Unidades de Negocio (Funcionalidades Cotizador por UN —entre 3 y 27
  registros por UN—, Líneas por UN, Vendedores por UN/LN, Sucursales, Descuentos/Listas
  de Precios, Productos↔UN, Stock, Líneas de Crédito, Cartera, Segmentos, Regiones
  Woocommerce, más Oportunidades/Cotizaciones/OV/Posibles Clientes). Dejé checklist
  y estimación en `zoho/config/checklist-crear-nueva-un.md`: dificultad media,
  ~4–7 días hábiles de trabajo propio, 2–3 semanas de calendario si el
  proveedor (Creator/ERP) tiene que habilitarla. Nada se tocó en el CRM.
- 09-12 (cont.): Simón aclaró que la UN nueva es **igual a MIV (Inamar Vapor)**, con otro
  nombre, **no usa Creator** y Productos está por definir. Relevé lo que tiene MIV en
  Producción: 7 Funcionalidades Cotizador, 4 Líneas por UN, 18 Vendedores por UN,
  7 Vendedores por LN, 3 Sucursales, 0 Listas de Precios, >200 Productos, >200 Stock.
  Plan concreto en `zoho/config/plan-nueva-un-clon-miv.md`. Estimación baja a
  ~3–4 días hábiles. Pendiente: nombre de la UN, vendedores, líneas, sucursales, perfiles.

## 2026-12-09 — Contacto no aparece en el Cotizador (Ferretería Brasilia)
- Simón preguntó por qué en el Cotizador solo salen 2 de 3 contactos de
  FERRETERIA BRASILIA LIMITADA. Falta **Roger Lara Noguera**: contacto
  antiguo sin Tipo de Contacto / Departamento / Cargo, y su último envío a
  ERP/Creator salió con `isActive: false` y `typeContact: null` (aunque en
  CRM figura Activo). Propuesto completar esos campos y guardar para
  re-sincronizar. Pendiente OK. Detalle en
  `zoho/config/caso-contacto-no-aparece-cotizador-ferreteria-brasilia.md`.

## 2026-12-10

- Simón planteó alternativa a la UN nueva: un **Tipo de Negocio "Fabricación" dentro de MIV**
  con productos genéricos relacionados. Relevé: Tipos de Negocio por UN (`L_neas_porUN`) es
  solo Nombre + UN; el lookup `L_nea` filtra por UN y el Client Script ya lo muestra para
  Inamar Vapor → basta crear el registro. Genéricos ya existen como patrón (88888888 Inamar
  Izaje, 77777777 Geosintéticos, 777777777 Rental, 9999999 Maquinaria). Los productos se
  vinculan a la UN, **no** al Tipo de Negocio. Propuesta (opción A simple por nombre / B con
  campo + validación) en `zoho/config/propuesta-tipo-negocio-fabricacion-miv.md`.
  Esfuerzo ~1 día (A) vs 3–4 días de la UN nueva. Nada aplicado en el CRM.
- 10-12 (cont.): Simón confirmó que Fabricación **no pasa por el ERP**, todo nativo CRM.
  Agregado a la propuesta: códigos de genéricos libres (prefijo propio) y **cortar el
  envío al ERP**: "Confirmar la Cotización" llama "Crear Orden de Venta" (→ ERP), hay que
  excluir Tipo de Negocio = Fabricación y darle un cierre sin ERP (patrón "Ganada por B2b").
  Pendiente: si Fabricación necesita OV en el CRM.
- 10-12 (cont.): Definido: Tipo de Negocio **"Fabricación"** en MIV; genéricos los crea
  Simón; al ganar basta **Cerrada Ganada**, sin OV ni ERP. Hallazgo: en Producción MIV tiene
  **0 Cotizaciones Cerrada Ganada y 0 OV** — gana solo en la Oportunidad (34 Cerrada Ganada),
  nunca pasa por "Confirmar la Cotización" (la que manda al ERP). Por eso **no hay que tocar
  el Plan de acción**: basta crear el Tipo de Negocio + genéricos. Guía de Sandbox reescrita en
  `zoho/config/propuesta-tipo-negocio-fabricacion-miv.md`. Nada aplicado en el CRM.
- 10-12 (cont.): Códigos para los 5 genéricos de Fabricación: **MIVFAB-01 … MIVFAB-05**
  (prefijo libre, verificado). `FAB…`/`FABR…` ya están usados por productos ERP de fabricación.
- 10-12 (cont.): Simón no quiere alusión a MIV. Cambiado a códigos **FABGEN-01 … FABGEN-05**
  (libres) y nombres **"Genérico Fabricación - …"** (empezar por Genérico porque existen productos
  ERP "FABRICACION …").
- 10-12 (cont.): Revisé la ficha del 1er genérico (captura de Simón, Sandbox). Ajustes: SKU
  `[VAP]FABGEN-01` (no `[FAB]`, prefijo = empresa Inamar Vapor), nombre "Genérico Fabricación -
  Servicio mecanizados", precio por unidad y moneda original CLP/1 (estaban vacíos), precio
  mínimo 0, Gravable desmarcado (productos MIV van sin impuesto). Ficha tipo en la propuesta.
- 10-12 (cont.): Lista definitiva de genéricos: Servicio mecanizados (01), Estructuras (02),
  Cilindrados (03), Corte plasma (04), Overhaul (05). Simón los crea clonando FABGEN-01 en Sandbox.

## 2026-12-11

- Simón pidió cómo probar Fabricación en Sandbox. Dejé checklist de 15 pruebas (Tipo de Negocio
  visible solo en MIV, cotización con los 5 genéricos, IVA/PDF, enviar, clonar, ganar sin OV,
  perder, informes) en `zoho/pipeline/checklist-pruebas-fabricacion-miv-sandbox.md`.
- 11-12 (cont.): Simón no pudo "desplegar" Fabricación de Sandbox a Producción. Causa: lo
  hecho son **registros** (1 Tipo de Negocio + 5 productos), y el despliegue del Sandbox solo
  lleva configuración, no datos. Hay que crearlos en Producción. Verificado: en Producción aún
  no existen (ni Tipo de Negocio "Fabricación" ni códigos FABG…). Ofrecí crearlos yo vía API
  con su OK.

## 2026-12-14

- Simón preguntó por qué COT-CONST-5426 tiene "Unit" 9600 si el vendedor puso 2800. Revisado:
  2800 es la **Cantidad** y está bien (total USD 4.060 = 2.800 × 1,45). "Unit" quedó con 9600
  arrastrado de la cotización original COT-CONST-5067 (la 5426 es un clon hecho por el
  Cotizador, que al cambiar la cantidad no recalculó "Unit"). La OV heredó el mismo 9600.
  Caso en `zoho/pipeline/caso-cot-const-5426-unit-9600-arrastrado.md`. Nada tocado en el CRM.
- 14-12 (cont.): Rastreado el origen del 9600: cadena COT-CONST-4236 (28-10, cantidad 9.600)
  → 4469 (cant. 19.000) → 5067 (cant. 1.600) → 5426 (cant. 2.800), todas de la misma
  oportunidad. "Unit" se quedó en 9.600 desde la 4236; el Cotizador nunca lo recalcula al copiar.
- 14-12 (cont.): Simón pidió que "Unit" no quede pegado al clonar. Propuesta: dejarlo igual a
  la **Cantidad** (no en 0, que no existe en ninguna cotización): (A) pedir arreglo al proveedor
  del Cotizador y (B) función + regla de flujo en Cotizaciones al crear/editar que iguala
  Unit = Cantidad. En `zoho/config/propuesta-unit-igual-cantidad-al-clonar.md`. Sin aplicar.
- 14-12 (cont.): Simón preguntó por qué el JSON de la OV 5426 al ERP trae "- null" y
  "|| null ||". Causa: la función de integración concatena campos y, si están vacíos,
  Deluge escribe la palabra "null" (descripción de línea vacía → "- null"; comentarios
  vacíos → "|| null ||"; mismo origen del "null" en el asunto COT-CONST-null-5426).
  Arreglo va en la función (usar ifnull), no en el CRM. Caso en
  `zoho/pipeline/caso-json-erp-ov-texto-null.md`. Nada tocado en el CRM.
- 14-12 (cont.): Simón aclaró que le importa el "- null" de la **descripción**. Verificado:
  descripción vacía en la línea de la OV, en la línea de la cotización y en la ficha del
  producto 4241000000400 → la función pega "Producto - null". Afecta a toda OV cuya línea
  no tenga descripción. Arreglo en la función (ifnull); parche manual: escribir texto en la
  descripción de la línea. Actualizado el caso.
- 14-12 (cont.): Simón pasó el código de `standalone.envioOVERP`. Causa real del "- null":
  error de tipeo `prod.get("Descritpion")` (no existe) → la descripción va null en **todas**
  las OV. Propuesta de reemplazo (corrige tipeo + omite " - " si no hay descripción) en
  `zoho/config/propuesta-envioOVERP-descripcion-sin-null.md`. La aplica Simón (no tengo
  acceso a editar funciones). `comments` solo anotado, sin cambiar.

## 2026-12-15

- Simón pidió que Rosita Zamora (rol Cubicador) vea las Cotizaciones y Oportunidades de
  Lorena Argomedo y Braulio Guzmán (rol KAM). Hallazgo: esas oportunidades no están a nombre
  de ellos sino de presupuesto (Ancao, Herrera, Lledo, Alarcon) con **KAM Asociado** =
  Lorena (125) / Braulio (109); sus cotizaciones (~187) son de los mismos dueños. Cotizaciones
  no tiene campo KAM. Ya existe la regla "R:PMEV a R:Cubicador" (solo Lledo). Propuesta:
  Oportunidades → regla por criterio KAM Asociado → Rol Cubicador; Cotizaciones → reglas
  desde roles Jefe de Presupuesto e Ingeniero de Presupuesto → Cubicador (incluye ~46 extra);
  alternativa exacta con campo KAM en Cotizaciones. En
  `zoho/config/propuesta-rosita-ver-cotizaciones-oportunidades-kam-miv.md`. Nada tocado en el CRM.
- 15-12 (cont.): Alcance confirmado por Simón (Teams): Rosita **ver y editar** Oportunidades y
  Cotizaciones de Braulio, Lorena, **Jorge Ancao y Francisco Lledo**. Propuesta final: reglas
  **por criterio** → Rol Cubicador, Lectura/escritura. Oportunidades: KAM Asociado = Lorena/Braulio
  OR Propietario = Ancao/Lledo/Lorena/Braulio. Cotizaciones (sin KAM): Propietario = Ancao, Lledo,
  Herrera, Alarcon, Lorena, Braulio (13 extra de Herrera). Se usa criterio y no rol porque el rol
  de Ancao lo comparte Alarcon. Verificar que el perfil Vendedor MIV tenga "Editar". Actualizado
  el mismo archivo de propuesta. Nada tocado en el CRM.

## 2026-12-15 — Proceso de aprobación Rental en Producción (capturas)

- Simón mandó capturas del proceso "UN Rental - Arriendo" en Producción
  (Sandbox está distinto): 6 reglas, 2 por zona (superó 15% No → Jefe
  Ventas Zona; Sí → Jefe Zona → Gerente Rental en cadena). Aprobadores por
  rol. Regla Norte >15% tiene "Todos" en vez de "Cualquier". Estado
  objetivo (5 reglas, sin cadena) documentado en la guía. Pendiente:
  confirmar quitar la cadena y si el Gerente es Andrés solo o el rol
  (incluye Carlos Moraga).

## 2026-12-16 — Botón "Ganar sin ERP" en Cotizaciones (propuesta)

- Simón pidió un botón igual a "Volver a Creada" (transición común, solo admins)
  pero que gane la Cotización de inmediato sin pasar al ERP. Propuesta: transición
  común **"Ganar sin ERP"** en el Plan de acción de Cotizaciones, desde todas las
  fases abiertas → Cerrada Ganada, propietarios = usuarios admin, nota obligatoria,
  pestaña DESPUÉS **vacía** (sin "Crear Orden de Venta", que es la que manda al ERP;
  mismo patrón que "Ganada por B2b"). Ojo: revisar reglas de flujo sobre Cerrada
  Ganada. En `zoho/pipeline/propuesta-transicion-maestra-ganar-sin-erp.md`.
  Nada tocado en el CRM.
- 16-12 (cont.): Capturas de "Ganar sin ERP" armada: DURANTE con Notas obligatoria y
  DESPUÉS vacío (OK). Falta: marcar **"Transición común"** (estaba desmarcada) e incluir
  todos los estados menos los cerrados; ANTES (propietarios admin) no se vio en captura.
- 16-12 (cont.): Captura ANTES de "Ganar sin ERP": Transición común marcada, propietarios
  David Carrasco Garrido y Simon Tirapegui (ambos perfil Administrator, verificado), sin
  criterios → OK. Otros admins activos: Infraestructura Emaresa, M. del Carmen Cox, Estephania
  Muena (no incluidos). Falta: confirmar "Incluir todos los estados" sin cerradas, publicar, probar.
- 16-12 (cont.): Estados de origen de "Ganar sin ERP": todos marcados menos Cerrada Perdida
  (Cerrada Ganada no aparece por ser el destino) → OK. "Creada" no figura en la lista
  (no sería estado del Plan de acción). Sugerido decidir si sacar "Recotizada". Falta publicar y probar.
- 16-12 (cont.): Simón probó en Sandbox con COT-CONST-999999-0167 y reportó "crea OV". La OV
  de la lista relacionada tiene hora de creación **25-11-2026 15:58** (no de hoy) → sería una
  OV de pruebas anteriores, no creada por "Ganar sin ERP". (La cotización no existe en
  Producción, es de Sandbox — no la puedo ver.) Pedido: revisar cronología de hoy o repetir
  la prueba con una cotización sin OV previa.
- 16-12 (cont.): **Prueba OK en Sandbox** con COT-CONST-999999-0194: quedó Cerrada Ganada,
  **sin OV**. La Oportunidad (261216-OP-CONST-200-000198) sigue en Creada — esperado.
  Propuesta marcada como probada. Pendiente: replicar en Producción.
- 16-12 (cont.): Simón preguntó si la Oportunidad también se puede ganar. Sí, pero solo
  ejecutando una transición del Blueprint de Oportunidades por API (Fase bloqueada por
  Blueprint). Propuesta: transición común admin "Ganar sin ERP" en Oportunidades + función
  `ganarOportunidadDesdeCotizacion` (busca la transición por nombre y la ejecuta vía
  /actions/blueprint con conexión zoho_crm) llamada en DESPUÉS de "Ganar sin ERP" de
  Cotizaciones. Código en `zoho/config/funciones/`, pasos en la propuesta. Nada aplicado.
- 17-12: Simón decidió: no borrar las reglas antiguas sino dejarlas
  inactivas (se neutralizan con condición imposible "% < 0", porque Zoho
  no desactiva reglas sueltas de un proceso de aprobación); tramo >15% lo
  aprueba el rol Gerente Rental y él saca a Carlos Moraga del rol.

## 2026-12-18 — Cotizador: pasar de USD a CLP borra los ítems

- Simón reportó que al pasar una cotización de USD a CLP **en el Cotizador (Creator)**
  se borran los ítems. Creator no está al alcance del MCP → causa probable: script
  "Al ingresar datos" del campo Moneda que limpia el subformulario o lo rearma con la
  lista de precios de la moneda nueva. Pedido el script; arreglo propuesto: convertir
  las líneas con el dólar en vez de borrarlas. Caso en
  `zoho/config/caso-cotizador-cambio-usd-a-clp-borra-items.md`. Nada tocado.

## 2026-12-22 — Jaime Zúñiga recibe avisos de aprobación de Zona Sur

- Jaime (jefe Zona Norte) pidió dejar de recibir solicitudes del sur. Causa: la regla de
  flujo "Notificar jefe zona Sur Rental" (Cotizaciones) manda el correo a Eduardo Roldán **y**
  a Jaime. El proceso de aprobación está bien (solo Eduardo), por eso ahí no se veía nada.
  Verificado en COT-REN-7846 y 7837. Pendiente: Simón quita a Jaime del "Para" (no hay
  herramienta para editar reglas de flujo). Caso en
  `zoho/config/caso-jaime-zuniga-recibe-avisos-zona-sur-rental.md`. Nada tocado en el CRM.
- 22-12: Simón mandó captura de las propiedades del campo Moneda de Cotización (radio:
  CLP por defecto, UF, USD, EUR). Ahí no hay scripts; le pedí abrir "View Field
  References" o el flujo "User input of a field" de ese campo y pegar el código.
- 22-12 (cont.): Simón subió el export completo del Cotizador (.ds), guardado en
  `zoho/reference/creator/cotizador-EMARESA-2026-12-22.ds`. **Causa confirmada**: flujo
  "Mostrar Valor Moneda != CLP" (on user input de Moneda_de_Cotizaci_n) hace `clear` de
  los 6 subformularios al cambiar la moneda (es intencional). Script de reemplazo que
  convierte las líneas con valor moneda vieja ÷ nueva (CLP=1, 0 decimales en CLP) y
  activa `calcular`: `zoho/config/creator/cotizador-moneda-on-user-input.deluge`.
  Pendiente: Simón lo pega y prueba en Development.
- 22-12 (cont.): Simón preguntó por qué limpiarían en vez de recalcular (lógica de precio
  compleja y duplicada por UN, ~66 consultas de descuentos al CRM) y notó que convertir al
  dólar del día no respeta la lista (USD 10 / $10.000). Eligió la versión **recomendada**:
  mantener productos y recargar el precio de lista en la moneda nueva (precio propio de
  Moneda Original si existe, si no pesos ÷ valor), reaplicando Dto Base/Adicional del
  producto, Desc. Adicional y Descuento de la línea; precios escritos a mano, ficticios y
  Rental se convierten al valor del día. Rearma las líneas (clear + insert, patrón de la app).
  Script v2 en `zoho/config/creator/cotizador-moneda-on-user-input.deluge`; pruebas en el caso.
  Para publicar a Producción hace falta permiso de Publish en Creator. Pendiente: prueba en Development.
- 14-12 (cont.): Simón preguntó si el clonar puede dejar "Unit" en blanco o recalcularlo. Sí,
  ambas son posibles en el Cotizador (lo hace el proveedor). Dato: las cotizaciones COT-FRT y
  MAK ya tienen Unit vacío, así que en blanco es viable. Recomendado recalcular = Cantidad;
  hay que preguntar al proveedor si el ERP usa Unit/Real_Unit. Propuesta actualizada.
- 23-12: Simón reportó 2 oportunidades sin nombre (OP-REN, OP-II) y 2 cotizaciones pegadas en
  "Pendiente de revisión" sin motivo (COT-CONST-465-5627, COT-CONST-466-5571). Falla común: desde
  las 11:03-11:08 varias funciones automáticas no figuran ejecutadas; 4 oportunidades seguidas sin
  número. Causa de fondo pendiente: Simón debe revisar fallas/uso de funciones en Configuración.
  Caso en `zoho/pipeline/caso-funciones-no-corren-2026-12-23.md`. Nada tocado en el CRM.
- 23-12 (cont.): captura de fallas de Simón: la conexión `zcreator` (CRM con Creator) perdió la
  autorización; por eso no corre la numeración y probablemente tampoco la validación (error genérico
  `{0}`). Pendiente: Simón la reautoriza, luego "Revisar" en las 2 cotizaciones y "Volver a ejecutar"
  la numeración en las 4 oportunidades. Nada tocado en el CRM.
- 23-12 (cont.): Simón pegó el código de SB Validar Cotizacion (guardado en
  `zoho/reference/funciones/`). Corrige lo anterior: usa la conexión `zoho_crm`, no `zcreator`, y
  falla en su primera consulta. Hay que revisar/reautorizar **ambas** conexiones; sospecha: la cuenta
  que las autorizó. A las 11:42 seguía fallando (5 oportunidades sin número). Nada tocado en el CRM.
- 23-12 (cont.): al entrar con la cuenta Infraestructura Emaresa, Zoho avisa "Ha escrito una contraseña
  anterior": la clave fue cambiada (no se sabe cuándo ni quién). Causa muy probable de la caída de las
  conexiones; falta confirmar hora del cambio y que esa cuenta las autorizó. Pendiente: conseguir la
  clave vigente (sin cambiarla de nuevo) y reautorizar `zoho_crm` y `zcreator`.
- 23-12 (cont.): revisión 12:04. Las funciones que usan Creator **se recuperaron** (12:01-12:04): la
  oportunidad nueva 261223-OP-REN-006864 se numeró sola. Las que usan `zoho_crm` **siguen sin figurar**
  aunque la conexión aparecía en verde (~11:50): COT-CONST-465-5627 sigue pegada tras "Revisar" de las
  12:03:56, y "SB Validar cierre de cotizacion SSTT" no corre en COT-REN-7881. Pendiente: reautorizar
  `zoho_crm` con la cuenta de infraestructura; volver a ejecutar la numeración en las 5 anteriores.
- 23-12 (cont.): tras reautorizar `zoho_crm`, "SB Validar Cotizacion" corrió: COT-CONST-465-5627 a
  "Lista para Confirmar" (12:11:58) y COT-CONST-466-5571 a "Sin Stock suficiente" (12:13:32, SKU
  9070000002904 en 0; rechazo real). **Ojo**: en 5571 no corrió cuando "Revisar" lo apretó Manuel Ortiz
  (12:12:16, 12:12:41, 12:13:03) y sí cuando lo apretó Simón (12:13:23). Sospecha: `zoho_crm` quedó
  usando las credenciales de cada usuario ("Use credentials of login user") en vez de una compartida.
  Pendiente: revisar esa opción y probar con un vendedor; numerar las 5 oportunidades (11:08-11:42).
- 23-12 (cont.): **corrige la sospecha anterior**: `zoho_crm` tiene "Credentials of login user" en **No**
  (compartida, creada por Departamiento, conectada). Y sí corre para vendedores: con Walter Uribe,
  "SB Validar cierre de cotizacion SSTT" (usa `zoho_crm`) corrió a las 12:13:48. Con Manuel
  Ortiz, en cambio, esa función tampoco figura a las 12:14:35: sigue fallando con su usuario, sin causa
  conocida (posible demora/sesión antigua, sin verificar). Pendiente: que entre de nuevo y pruebe.
  COT-CONST-465-5627 cerrada ganada (B2B 986198). Pendiente: numerar las 5 oportunidades (11:08-11:42).
- 23-12 (cont.): 12:20, a Manuel Ortiz le falla el Cotizador (Creator) al abrir "Generar Cotizaciones" desde
  una oportunidad: "Error occurred please contact application owner". Quedan vacíos Región, Oportunidades y
  Cód Vendedor, justo lo que el Cotizador trae del CRM con **su propia** conexión `zoho_crm` (según el .ds
  del 22-12). Causa probable: también quedó sin autorización; es distinta de la `zoho_crm` del CRM.
  Pendiente: reautorizarla en Creator con infraestructura (`zoho_oauth_connection` es para Sandbox).
- 23-12 (cont.): reautorizada la conexión `zoho_crm` de Creator, **el Cotizador volvió**: 12:34 COT-REN-7890,
  12:35 COT-CONST-376-5630, 12:37 COT-CONST-466-5631 (Manuel Ortiz), las 3 con vendedor y oportunidad.
  `zoho_crm` del CRM confirmada para vendedores: "SB Verificar Empresa" corrió con Cristian Nuñez (12:27:31).
  Pendiente: numerar OP-REN 11:08 y OP-II 11:13, 11:17, 11:26, 11:42; Sandbox (`zoho_oauth_connection`)
  solo si falla. Lección: al cambiar la clave de infraestructura, reautorizar CRM **y** Creator.
- 23-12 (cont.): **corrección a lo anterior**: crear cotizaciones ya funciona, pero la validación **sigue sin
  correr con Manuel Ortiz**. COT-CONST-466-5631: Validar 12:38:32 y Revisar 12:38:40, sin "SB Validar Cotizacion"
  ni "SB Validar cierre..." (ambas usan `zoho_crm`) hasta las 12:39:22. Con Simón, Uribe y Nuñez sí corrieron
  funciones de `zoho_crm`. 5631 es de prueba y duplica a COT-CONST-466-5626 (Hacomaq, $59.590, ya ganada, misma
  oportunidad 006541): no confirmarla. Pendiente: ver el error de las 12:38 en la lista de fallas.
- 23-12 (cont.): lista de fallas (captura de Simón): desde las 12:12 el error ya es explícito,
  `UnAuthenticated Connection: zoho_crm`, en registros de Manuel Ortiz (12:12-12:38) y una oportunidad de
  Sebastián Villarroel (12:12). Con Simón, Uribe (12:13) y Nuñez (12:27) sí corrió. Hipótesis sin verificar:
  Zoho guarda el estado "desconectado" para quienes usaron la conexión mientras estaba revocada (Manuel apretó
  Revisar 12:09). Plan: Manuel cierra sesión y prueba; si sigue, reautorizar una vez sin nadie validando; si
  sigue, soporte de Zoho.
- 23-12 (cont.): 12:44, Manuel Ortiz probó otra vez: mismo `UnAuthenticated Connection: zoho_crm`. Siguiente
  paso indicado: reautorizar `zoho_crm` del CRM con todos los vendedores en pausa, probar Simón, Walter y Manuel
  en ese orden; si sigue, caso a soporte de Zoho. Mientras, Simón aprieta "Revisar" por Manuel.
- 23-12 (cont.): **`zoho_crm` ya corre con Manuel Ortiz**: "SB Validar cierre..." figura ejecutada a las 12:58:50
  en COT-CONST-466-5631 (falta verlo en "SB Validar Cotizacion"). A Manuel solo le sale "Perder Cotización" en la
  5631 tras "Volver a Creada" (12:57): quedó con Revisión Realizada = sí y el detalle de la validación anterior;
  probable condición de la transición "Validar Cotización" (el MCP no lee el Blueprint, sin confirmar).
  Efecto de la prueba: la oportunidad 261223-OP-CONST-466-006541 (id 5404724000650210742), ya ganada con la 5626,
  pasó de Cerrada Ganada a Cotización Enviada (12:38:25). Propuesta, espera OK de Simón: perder la 5631 y después
  devolver la oportunidad a Cerrada Ganada, cierre 23-12-2026.
- 23-12 (cont.): COT-CONST-465-5627 está Cerrada Ganada sin orden de venta: Walter Uribe la cerró con
  **"Ganada por B2B"** (12:13:46, pedido B2B 986198), camino que por diseño no genera OV ni pasa por el ERP. No es
  parte de la falla de conexiones: "SB Crear Orden de Venta" solo corre en "Confirmar la Cotización", y hoy después
  de la caída se crearon OV-COT-CONST-130-5629 (14:15) y OV-20261211-COT-II10015-3335 (15:00).
  Pendiente: Walter confirma si el pedido 986198 existe; si fue botón equivocado, definir cómo rehacerla.
- 23-12 (cont.): **ERP → CRM detenido desde las 11:01:34** (sin pedidos nuevos ni estados; antes cada ~10 min). Coincide con el
  cambio de clave; TI/proveedor debe revisarlo. OV-COT-CONST-130-5629 y OV-20261211-COT-II10015-3335 con error 500 del ERP:
  buscar en el ERP antes de reenviar. El 986198 de la 5627 calza con numeración ERP. Detalle:
  `zoho/pipeline/caso-erp-no-actualiza-crm-2026-12-23.md`.
- 23-12 (cont.): 5629 reenviada 2 veces (15:22) con el mismo error; revisar duplicados en el ERP. Rental sí llega al ERP
  (4 OK después de la caída); órdenes de venta: 2 enviadas, 2 con error.
- 23-12 (cont.): 5629 con sucursal corregida sigue fallando (5 envíos). Dato clave: los errores de hoy vuelven en 2-4 s; los
  anteriores, que sí terminaban con pedido, en ~21-24 s → hoy probablemente NO se crea el pedido. Escalar al proveedor del ERP.
- 23-12 (cont.): Error "unauthenticated connection zoho_crm" en Detalle de Log ERP de clientes: solo 2 quedaron así, FERNORTE
  (5404724000044607287, 12:17) y CONSORCIO RABINFINITE SPA (5404724000650290073, cliente nuevo, 12:40; pudo no crearse en el ERP).
  Son de la ventana previa a la reparación; desde las 12:53 hay 9 clientes enviados OK al ERP (último 15:22). Se corrigen
  editando y guardando la cuenta (vuelve a correr "Enviar Cliente a ERP Edición"). A Creator llegaron bien.
- 23-12 (cont.): las 5 oportunidades sin número (11:08-11:42) ya están numeradas (006871, 003270-003273). Pendiente cerrado.
- 23-12 (cont.): el ERP recibe clientes y cotizaciones Rental; solo fallan las órdenes de venta. 5629 modificada otra vez a las 15:34.
- 23-12 (cont.): FERNORTE reenviado OK al ERP 15:44:28 (Simón editó sitio web, código postal y celular a las 15:44:16; la respuesta
  tardó 12 s, por eso la pantalla aún mostraba el error viejo). Queda pendiente solo CONSORCIO RABINFINITE SPA.
- 23-12 (cont.): CONSORCIO RABINFINITE SPA enviado OK al ERP 15:47:21. Ya no quedan clientes con el error de conexión. La ficha
  está sin dirección, comuna, giro ni teléfono; sitio web cargado trabajosenminera.com (dudoso, por confirmar).
  Al revisar, sin novedades en 5629/3335 ni en ERP → CRM (detenido desde 11:01).
- 23-12 (cont.): 16:26, a Manuel Ortiz le vuelve a fallar el Cotizador al abrirlo desde la oportunidad 261223-OP-CONST-466-006565
  (5404724000650376053, OPTIMIZA SPA, repuestos): "Error occurred please contact application owner". Oportunidad, cliente y contacto
  están bien y con ID de Creator; en noviembre Manuel cotizó a ese cliente (COT-CONST-466-4895).
  Se detiene antes de cargar Estado de Cliente y Oportunidades. Primer paso sospechoso según el .ds del 22-12: "Obtener Cartera"
  (lee la oportunidad con la `zoho_crm` de Creator). Sin confirmar: falta el registro de errores de Creator.
  No es caída general: desde oportunidad cotizaron Marchant 16:10, Sandoval 16:12 y Landa 16:14 (Inamar y Rental). En Construcción,
  desde las 12:37 no hay ninguna cotización creada desde una oportunidad (sí directas, hasta 16:09); Muñoz (006562, 15:56) tampoco
  tiene. Falta saber si es Manuel o Construcción: que Simón abra la misma oportunidad sin enviar.
- 23-12 (cont.): Rental ganadas desde las 11:01: 7891, 7888, 7897, 7901 y 7770 (16:01), las 5 recibidas por el ERP.
- 23-12 (cont.): **causa muy probable del error de la 006565** (también le falla a Simón): la sucursal del cliente tiene ID_Creator
  vacío; se borró el 10-12 en un doble envío a Creator. Hay 157 sucursales igual. No es de la caída de hoy ni de Construcción (Muñoz
  cotizó 16:32). Corrige la sospecha de la conexión `zoho_crm`. Propuesta sin aplicar, espera OK:
  `zoho/config/propuesta-sucursales-clientes-sin-id-creator.md`.

## 2026-12-23 — Cotizador moneda: versión corta (solo precios en cero)

- Simón preguntó por qué la v2 tenía 614 líneas vs 68 del original y pidió que solo **borre
  los precios y mantenga todo lo demás**. Script v3 (~245 líneas): rearma las líneas
  copiando producto/cantidad/descripción/bodega/fechas/% descuentos y deja Precio Lista,
  Importe, Subtotal, IVA y Total en 0 (en 0 para no romper `calcular`); aviso al vendedor.
  Limitación vista en el .ds: Precio Lista solo es editable si la UN tiene Sobreprecio
  (escribir 0 carga la lista); sin eso hay que re-elegir el producto (reinicia cantidad y
  descuento). Mismo archivo `zoho/config/creator/cotizador-moneda-on-user-input.deluge`.
  Pendiente: prueba en Development.
- 23-12 (cont.): Simón pegó la v3 en Creator y marcó error en la línea 65. Causa probable:
  variables `f`/`r` reusadas para filas de distintas tablas (Deluge no permite cambiar el
  tipo). Corregido con variables propias por tabla. Pendiente: volver a pegar y probar.
- 23-12 (cont.): Captura del error real: "Variable C_digo_Cliente does not exist in
  ZC_SUBFORM_60" → en Development la tabla de Construcción no tiene Código Cliente
  (Development ≠ export). Quitada esa línea del script.

## 2026-12-24 — Sucursal de Optimiza: ID de Creator repuesto
- Con OK de Simón, 09:32: `ID_Creator` de la sucursal 5404724000645676189 pasó de vacío a 4389062000013942192. Se hizo sin
  disparar flujos, para que el envío a Creator no lo borre. La oportunidad 006565 ya lo ve. Falta probar el Cotizador.
- Ojo: si alguien edita esa sucursal, corre el envío a Creator; no se sabe si volvería a borrarlo. Pendientes: las otras 156
  y corregir la función.
- 24-12 (cont.): Simón confirma que el Cotizador ya abre desde la 006565: **causa confirmada** (sucursal sin ID_Creator).
  Quedan 156. Siguiente paso: pedir a Simón la exportación del reporte "Sucursales de Clientes Reporte" del Cotizador (con ID y
  ID CRM) para cruzarla, y el código de "Enviar Sucursales de Cliente a Creator".

## 2026-12-24 — COT-CONST-null-5632: en Enviada solo sale "Perder Cotización"
- Simón la volvió a Creada (09:31), se editó y se envió (09:43). Quedó con Revisión Realizada = sí de la validación anterior
  (09:23); muy probable que eso oculte "Validar Cotización" (igual que la 5631). Sin cambios en Zoho: espera OK para
  desmarcarla. Arreglo definitivo: que "Volver a Creada" la desmarque. Ver `zoho/pipeline/propuesta-volver-a-creada-limpiar-revision.md`.
- Aparte: la oportunidad 006551 está en USD con Importe 56.830.352,81, que son pesos (la cotización pasó de USD a CLP el 24-12).
  Infla el pipeline a CLP 57.448 millones. Pendiente corregir (con OK).
- 24-12 (cont.): con OK de Simón, 09:58:45: en la 5632 `Revisi_n_Realizada` = no y `Detalle_Revisi_n` vacío, sin disparar flujos.
  Falta que Solange Jorquera confirme si ya le aparece "Validar Cotización" (eso confirmaría la causa).
- Propietarios vistos en captura (transición no visible en ella, se asume "Validar Cotización"): Propietario del registro, KAM,
  Asistente de Ventas AyJ, Asistente Comercial ZC + grupos IyF y Const - Asistentes de Ventas. Solange tiene rol "Asistente de
  Ventas" (no está en la lista): depende del grupo Const. Criterios aún sin ver.
- Simón está agregando la actualización de campo "Limpiar Revisión Realizada" en "Volver a Creada"; sin confirmar que esté publicada.
- 24-12 (cont.): **causa confirmada**: al desmarcar `Revisi_n_Realizada`, a Solange le apareció "Validar Cotización" en la 5632.
  Pendiente: publicar "Limpiar Revisión Realizada" en "Volver a Creada"; la 5631 sigue con la marca (es de prueba, no destrabar);
  moneda de la oportunidad 006551 (USD → CLP), espera OK.
- 24-12 (cont.): Simón armó la actualización de campo (Revisión Realizada, Estático, sin marcar) para "Volver a Creada" y cerró el
  tema ("ya estamos bien"). No se verificó que esté publicada ni en qué transición quedó. La moneda de la oportunidad 006551
  **no se cambió** (sin OK): sigue en USD con importe en pesos.
- 24-12: Script de moneda ya guarda en Creator. Al probar salió error al elegir Cliente
  ("Given index 0 is greater than the list size", línea 16): es otro flujo ("Obtener
  Oportunidades Cliente y Contacto"), que en Development busca al usuario logueado en el CRM
  Sandbox y no lo encuentra. No relacionado; se puede seguir con OK. Arreglo opcional
  (validar que la lista no venga vacía) anotado en el caso.
- 24-12 (cont.): Simón aclara que el error de Cliente sale apenas abre el Cotizador en
  Development (antes de probar la moneda). Le pasé el cambio para proteger la línea 16 del
  flujo "Obtener Oportunidades Cliente y Contacto" (solo Development por ahora) y la
  alternativa de revisar que su usuario exista con el mismo correo en el CRM Sandbox.
- 24-12 (cont.): Simón recuerda que el mismo error salió cuando se cambió la contraseña de la
  cuenta principal → causa probable: conexión `zoho_oauth_connection` (la que usa Development
  hacia el CRM Sandbox) quedó sin autorización. Producción (`zoho_crm`) OK: hoy siguen entrando
  cotizaciones. Arreglo: reconectar la conexión en Creator (Settings → Connections).
- 24-12 (cont.): Captura del inicio de Creator de Simón: el menú solo muestra Solutions y
  Environments (no Microservices) y el botón **Publish está deshabilitado** → su usuario no
  administra conexiones ni puede publicar. Reconectar `zoho_oauth_connection` y publicar a
  Producción lo tiene que hacer quien administra la cuenta principal de Creator. Para seguir
  probando: parche de 3 líneas en "Obtener Oportunidades Cliente y Contacto".

## 2026-12-29 — Cotizador falla desde la oportunidad 006640 (SERVICIOS REIZ): misma causa que Optimiza
- La sucursal 5404724000645651121 perdió su ID de Creator el 10-12 por el doble envío. Valor recuperado del historial:
  4389062000013931200. Propuesta sin aplicar, espera OK de Simón. Quedan 156 así (incluida esta); se propone recuperarlas todas.
  Detalle: `zoho/config/propuesta-sucursales-clientes-sin-id-creator.md`. Nada tocado en el CRM.
- 29-12 (cont.): 08:34, Simón editó y guardó la sucursal de REIZ: llegó bien al ERP, pero Creator volvió a responder "ya existe"
  y el ID sigue vacío. Editar y guardar **no** arregla este caso (sí servía para clientes con error de conexión): hay que
  escribir el ID directo, sin disparar flujos. Sigue pendiente el OK de Simón.
- 29-12 (cont.): con OK de Simón, 08:37:21: `ID_Creator` de la sucursal 5404724000645651121 (REIZ) = 4389062000013931200, sin disparar
  flujos. Falta que Simón o Manuel Ortiz prueben el Cotizador desde la 006640. Quedan 155 sucursales sin ID. No editar esa sucursal.
- 29-12 (cont.): Simón pidió el mismo arreglo para las otras 155. 08:57-08:58: `ID_Creator` repuesto en las 155 desde su historial, sin
  disparar flujos. Verificado: 0 sucursales sin ID y valores iguales al listado (entregado a Simón en el chat, no está en el repo).
  Falta: probar el Cotizador y corregir la función que borra el ID (Simón debe pasar el código). No editar esas sucursales hasta entonces.

## 2026-12-29 — Simón obtiene permisos de administrador en Creator (Producción)
- Simón informó que ya tiene el acceso (no verificado desde aquí: el MCP no llega a Creator). Antes, su usuario era administrador en Zoho One
  y en el CRM, pero Creator lo mostraba sin el menú Manage. Se guio el cambio desde la cuenta de infraestructura (Creator → Manage → Users).
- La app EMARESA usa ambientes: se edita en Development y se publica a Production. Reemplaza la nota anterior "Simón no tiene permisos de edición en Creator".
- Siguiente paso sugerido: corregir la función que borra el ID de Creator de las sucursales (falta que Simón pase el código).
- 29-12 (cont.): Simón preguntó cómo pasar a Producción "un cambio que habíamos hecho" en Creator; se asume el de moneda del Cotizador
  (USD → CLP), por confirmar. Se le dieron los pasos (Development → Stage → Production, sin vuelta atrás). Falta antes: terminar la prueba
  en Development y revisar que Código Cliente (Construcción) no salga como Deleted. Nada publicado. Detalle en
  `zoho/config/caso-cotizador-cambio-usd-a-clp-borra-items.md`.

## 2026-12-29 — Aprobación de descuento Rental Arriendo: proceso nuevo activo en Producción (entra Mauricio Correa)
- Simón activó "UN Rental Arriendo v2" y desactivó "UN Rental - Arriendo" (no borrar aún: es la vuelta atrás). Cambia el diseño del 17-12
  (cada tramo solo): por decisión de Simón es **secuencial** y cada aprobación avisa por correo al siguiente.
  Más de 5 a 10%: jefe zonal. Más de 10 a 15%: jefe zonal → Mauricio Correa. Más de 15%: jefe zonal → Mauricio → Gerente Rental.
- Sub Fase tras cada paso: "Aprobado por jefe zonal" (valor nuevo) → "Aprobado parcialmente subgerente" → "Aprobado por Descuento de Item - 1"
  (este último lo pone siempre el último aprobador y es el que deja la cotización aprobada).
- Correos: regla nueva "Notificar Subgerente Rental" (Sub Fase = Aprobado por jefe zonal, a Mauricio); "Notificar Gerente Rental" suma la
  condición "Aprobado parcialmente subgerente". Las tres de jefes zonales no cambian.
- Pruebas OK revisadas en el historial: COT-REN-8002 (12%) y COT-REN-8003 (18%), ambas Zona Centro. Cada correo salió una vez y en su turno.
  Las aprobaciones las hizo Simón como administrador; falta ver a Mauricio aprobar con su usuario. No se probaron Norte, Sur ni el tramo 5 a 10%.
- Vuelta atrás: desactivar v2 y "Notificar Subgerente Rental", y reactivar el proceso antiguo.
- Pendiente: 143 cotizaciones de Arriendo que ya estaban en Pendiente de Aprobación desde el proceso antiguo; decidir si Carlos Moraga sigue
  en Gerente Rental; COT-REN-7943 sin zona ni aprobador; cerrar las cotizaciones de prueba.
- 29-12 (cont.): Simón sacó a Carlos Moraga de Gerente Rental (13:26); ahora tiene el rol Subgerente de Operaciones. Verificado: en Gerente
  Rental queda solo Andrés Salah. Por confirmar: que el correo "Aprobacion Rental Gerente" no lo tenga puesto por nombre.

## 2026-12-30 — Sandbox: sigue el error al elegir Cliente en el Cotizador (línea 16)
- Simón confirma que falla desde el cambio de contraseña. Revisado en el .ds del 22-12: es "Obtener Oportunidades Cliente y Contacto";
  en Sandbox usa la conexión `zoho_oauth_connection` (Producción usa `zoho_crm` ahí). Causa muy probable: conexión sin autorización; sin
  confirmar, porque el MCP no llega a Creator ni al CRM Sandbox.
- Arreglo indicado: reautorizar `zoho_oauth_connection` con la cuenta de infraestructura, eligiendo el CRM **Sandbox** (no Producción).
  Simón ya es administrador en Creator (29-12), así que debería poder hacerlo. Si sigue, revisar que su usuario esté activo en el CRM Sandbox.
- El parche de la línea 16 no basta: el envío de la cotización al CRM lee el vendedor igual (línea ~8018 del .ds) y usa la misma conexión.
