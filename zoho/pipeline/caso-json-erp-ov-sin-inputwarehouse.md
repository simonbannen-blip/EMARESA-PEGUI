# Caso: OV sin `inputWarehouse` en el JSON al ERP

**Fecha**: 2026-12-21 · **Estado**: sin confirmar (falta el código de `standalone.envioOVERP`
o un JSON de ejemplo que sí traiga `inputWarehouse`)

## OV

OV-COT-CONST-376-5516 (id 5404724000649400235), Constructora Altius SpA, vendedor
Cristian Nuñez (376), UN Construcción, creada 21-12 08:53 por *Infraestructura Emaresa*.
El ERP la aceptó (`Nro_Pedido_ERP` 5194495, log "Order added successfully").

## Lo que hay en el registro

Todos los campos de "bodega" de la OV están **vacíos**:

| Campo CRM | Valor |
|---|---|
| `Sucursal` (lookup, cabecera) | vacío |
| `Depto_Oficina_Bodega` (cabecera) | vacío |
| `Ordered_Items.Bodega` (línea) | vacío |
| `Tipo_de_Cotizaci_n` | "1° Selección" → este es el que sale como `outputWarehouse` |

Comparación (OV creadas desde el 01-12):
- `Sucursal` solo viene lleno en OV de **Inamar Izaje** (siempre "INAMAR IZAJE SPA -CASA MATRIZ").
  En las de Construcción viene vacío.
- `Ordered_Items.Bodega` está vacío en **todas** las OV del mes.

## Hipótesis

La función arma `inputWarehouse` desde algún campo que en esta OV llega vacío, y cuando
está vacío **omite la clave** (en vez de mandar `null`). El candidato más probable es
`Sucursal`; si es así, a ninguna OV de Construcción le saldría.

## Comparación con una OV que SÍ trajo `inputWarehouse` (21-12)

OV-COT-CONST-465-5493 (id 5404724000648238977), Nautiparts, Walter Uribe, misma UN
Construcción, mismo Tipo de Cotización "1° Selección". Ojo: **también tiene vacíos**
Sucursal, Depto/Oficina Bodega y Bodega de línea → se descarta que salga de esos campos.

Diferencias entre ambas (OV y su cotización):

| Campo | 5493 (sí sale) | 5516 (no sale) |
|---|---|---|
| Términos y Condiciones (`Terms_and_Conditions`) | **"DISPONIBLE"** | vacío |
| Descripción de la línea en la cotización | "7 STOCK" | vacío |
| Tipo de Negocio / Línea | Construcción Repuestos | Construcción Equipos |
| Método de Envío | Envío por pagar en recepción | Envío pago por Emaresa |
| Transportista | PAREDES | DIRECTO EMARESA |
| Despacho | Puerto Montt (Los Lagos) | Santiago (RM) |
| Condición de pago | Efectivo o vale vista (contado) | Crédito simple 30 días |

Candidato más fuerte: **Términos y Condiciones = "DISPONIBLE"** (dato de disponibilidad
de stock) o el **Tipo de Negocio Repuestos** (los repuestos salen de una bodega
específica). Para confirmarlo falta ver qué valor trae `inputWarehouse` en el JSON de la 5493.

## Para cerrarlo

- Un JSON de otra OV que **sí** traiga `inputWarehouse` (para ver qué valor lleva), o
- el fragmento de `standalone.envioOVERP` donde se arma `inputWarehouse`.

Nada tocado en el CRM.
