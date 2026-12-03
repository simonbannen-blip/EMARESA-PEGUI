# Propuesta: transición maestra "Volver a Creada" (solo administradores)

**Estado:** propuesta — pendiente que Simón la arme en Zoho (Blueprint de Oportunidades).
**Fecha:** 2026-12-01

## Por qué

La Oportunidad 260908-OP-MIV-000285 quedó atrapada en "Actualización oferta":
el Blueprint no tiene salida hacia "Cotización Enviada" y Zoho no deja cambiar
la Fase a mano ni por API mientras el registro está en Blueprint
(`RECORD_IN_BLUEPRINT`). Hace falta una "llave maestra" para destrabar
oportunidades cuando el proceso no ofrece el camino correcto.

## Qué es

Una **transición común** del Blueprint de Oportunidades:

| Dato | Valor |
|---|---|
| Nombre | Volver a Creada |
| Desde | Todas las fases abiertas (no Cerrada Ganada / Perdida, salvo que se quiera reabrir) |
| Hacia | Creada |
| Quién la ve | Solo administradores (perfil Administrador, o los usuarios admin puntuales) |
| Durante | Campo obligatorio: nota "Motivo" (deja rastro de por qué se retrocedió) |

Desde "Creada" la oportunidad sigue el camino normal del proceso
(Generar Cotización → …).

## Cómo armarla

1. Configuración → Automatización → Blueprint → abrir el de **Oportunidades** → Editar.
2. Botón **"Transición común"** (arriba, junto a agregar fase).
3. Desde: marcar todas las fases abiertas. Hacia: **Creada**. Nombre: **Volver a Creada**.
4. Pestaña **Antes** → Propietarios de la transición → elegir **Perfil: Administrador**
   (si no aparece "Perfil", elegir los usuarios administradores uno por uno).
5. Pestaña **Durante** → agregar **Nota** obligatoria (motivo).
6. Guardar → **Publicar**.

## Prueba

- Entrar con un usuario admin a 260908-OP-MIV-000285 → ver botón "Volver a Creada" → usarlo.
- Entrar con un vendedor (o pedir a uno) → el botón **no** debe aparecer.
- Revisar que no se disparen reglas indeseadas al cambiar Fase a Creada.

## Ojo

- La Probabilidad baja a la de "Creada".
- Si se incluyen las fases cerradas en "Desde", también sirve para reabrir
  ganadas/perdidas — decidir si se quiere.

## Nota 01-12 (captura del Blueprint real)

- En el editor, la "C" junto al nombre de una transición indica que es común.
  Ya existen varias (Actualización oferta, Generar Cotización, Ganar/Perder/Declinar).
- "Generar Cotización" (común) lleva a **Cotización Enviada**: para el caso
  MIV-000285 basta con usar ese botón, no hace falta retroceder a Creada.

## Nota 03-12 (panel real de una transición en el editor)

Al hacer clic en la etiqueta de una transición, el panel derecho muestra:
- Casilla **"Transición común"** + link **"Incluir todos los estados"**.
- Pestañas **ANTES / DURANTE / DESPUÉS**.
- ANTES → **Propietarios**: acepta usuarios, grupos, portales o **roles**
  (no perfiles) — se eligen con el ícono de persona a la derecha del cuadro.
  Para "solo administradores": elegir los usuarios admin uno por uno (o un
  grupo "Administradores CRM" si existe).
- Ejemplo: "Actualización oferta" es común, propietarios = Propietario del
  registro, KAM, Rental - Coordinad…, sin criterios.
