# Plan: UN nueva = clon de MIV (Inamar Vapor)

Pedido 2026-12-09. La UN nueva funciona **igual que MIV (Inamar Vapor)**, solo cambia el nombre.
**No usa Creator** (cotiza nativo en el CRM, igual que MIV). **Productos: por definir** (Simón averigua).
Primero en Sandbox, después en Producción.

UN molde: **Inamar Vapor** (id Producción `5404724000032572626`).

## 1. Datos que tiene MIV hoy en Producción (relevado en vivo)

| Qué | Cantidad en MIV | Cómo replicar en la UN nueva |
|---|---|---|
| Registro de la UN | 1 | Crear a mano |
| Funcionalidades Cotizador por UN | 7 | Copiar (las puedo crear yo con OK) |
| Líneas por UN | 4 (Vapor Proyecto Equipos y Calderería, Vapor Proyecto Equipos Procesos, Vapor GLP, Vapor Proyecto Izaje) | Definir si la UN nueva usa las mismas líneas o líneas propias |
| Vendedores por UN | 18 | Definir qué vendedores atienden la UN nueva |
| Vendedores por LN | 7 | Idem, según las líneas |
| Sucursales | 3 (Vapor Industrial, CD Sta. Adela, "Prueba") | Definir sucursales de la UN nueva |
| Listas de precios / Descuentos por UN | 0 | Nada (MIV no usa) |
| Productos ↔ UN | más de 200 | **Pendiente** — lo está averiguando Simón |
| Stock | más de 200 | Normalmente lo carga el ERP — confirmar con el proveedor |

## 2. Configuración que hay que tocar (a mano en Ajustes, no se puede por API)

Todo lo que tenga criterio **"UN = Inamar Vapor"** hay que ampliarlo a "Inamar Vapor **o** UN nueva":

- **Plan de acción (Blueprint) de Oportunidades**: transiciones de "Actualización oferta" con criterio
  UN = Inamar Vapor (ver `zoho/pipeline/guia-sandbox-fase-actualizacion-de-oferta-inamar-vapor.md`).
- **Procesos de aprobación** y **Reglas de flujo de trabajo** que filtren por Inamar Vapor.
- **Perfiles**: decidir si los usuarios de la UN nueva usan los mismos perfiles
  (Vendedor MIV / Responsable de Área MIV y MAK) o perfiles nuevos. Si son perfiles nuevos,
  agregarlos también al **Client Script de clonar cotización**, que filtra por perfil.
- **Roles y reglas de compartir** (que vean sus propias oportunidades/cotizaciones).
- **Numeración** de Oportunidades/Cotizaciones (ej. `OP-MIV-xxxx`): definir el prefijo de la UN nueva.
- **Plantillas PDF** de Cotización/OV si llevan nombre o logo de la UN.
- **Vistas, informes y paneles** filtrados por Inamar Vapor.
- **ERP**: que la UN nueva exista y viaje con su código (lo ve el proveedor).

## 3. Estimación (sin Creator)

| Etapa | Tiempo |
|---|---|
| Definir datos (vendedores, líneas, sucursales, prefijo, perfiles) | 0,5 día |
| Sandbox: UN + datos + config + prueba de punta a punta | 1,5–2 días |
| Producción: repetir + validar | 1 día |
| Productos | Por definir (si se copian los de MIV es masivo, pocas horas) |
| **Total** | **~3–4 días hábiles** + lo que tarde el proveedor del ERP |
