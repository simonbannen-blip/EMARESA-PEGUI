# Caso: contacto no aparece en el Cotizador (Ferretería Brasilia)

**Fecha:** 2026-12-09
**Síntoma:** En el Cotizador (Creator, form "Generar Cotizaciones"), al elegir el
cliente FERRETERIA BRASILIA LIMITADA (CRM `5404724000056212178`), el campo
**Contactos** muestra solo 2 de los 3 contactos asociados en el CRM.

## Contactos del cliente en el CRM

| Contacto | Tipo de Contacto | Departamento | Cargo | Origen | Último envío al ERP/Creator |
|---|---|---|---|---|---|
| Evaristo Antriao (`5404724000547053238`) | Comercial | Comercial / Ventas | Vendedor / Representante de Ventas | CRM | `isActive: true`, `typeContact: Comercial` |
| Felipe Canio (`5404724000561184129`) | (sale "Comercial" en el Cotizador) | | | | |
| **Roger Lara Noguera** (`5404724000022338257`) | **vacío** | **vacío** | **vacío** | vacío | **`isActive: false`, `typeContact: null`** |

## Diagnóstico

- El Cotizador arma la lista como "Nombre - Tipo de Contacto" con los
  contactos que recibió desde el CRM (sincronización vía `ID_Creator`).
- Roger es un contacto antiguo (creado 2024-08-30 por Infraestructura) y
  quedó **incompleto**: sin Tipo de Contacto, Departamento ni Cargo.
- En el CRM figura `Activo = true`, pero el último envío registrado en
  `Detalle_Log_ERP` (2026-11-05) salió con **`isActive: false`** y
  `typeContact: null`. El Cotizador lo tiene como inactivo / sin tipo, y por
  eso lo filtra.

## Solución propuesta (pendiente OK de Simón)

Completar en el CRM el contacto Roger Lara Noguera:
- Tipo de Contacto: **Comercial** (o el que corresponda)
- Departamento del Contacto: **Comercial / Ventas**
- Cargo u ocupación: el que corresponda
- Verificar que **Activo** quede marcado

Al guardar, la integración vuelve a enviar el contacto al Cotizador/ERP con
`isActive: true` y tipo cargado; luego recargar el form del Cotizador.

Si después de eso sigue sin aparecer, el filtro está en el propio Creator
(fuera del alcance del MCP) y hay que revisarlo ahí.
