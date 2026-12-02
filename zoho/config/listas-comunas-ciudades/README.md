# Comunas y Ciudades faltantes en las listas del CRM (2026-12-02)

## Qué se reportó
Faltan comunas y ciudades en las listas desplegables.

## Qué encontramos
Todos los campos de Comuna y Ciudad del CRM (Clientes, Contactos, Posibles
Clientes, Oportunidades, Cotizaciones, Órdenes de Venta: facturación,
despacho, arriendo, correspondencia, empresa, formulario) usan **dos listas
globales**:

| Lista global | Valores hoy | Faltantes vs. las 346 comunas oficiales |
|---|---|---|
| `Comunas` | 430 (con duplicados con/sin tilde) | **2**: Paihuano (está mal escrita como "Paiguano") y Ránquil (solo existe "Ranquil" sin tilde) |
| `Ciudad` | 103 | **246** (Santiago, Ñuñoa, Providencia, Chiguayante, Hualpén, Peñaflor, Machalí, etc.) |

Corrigiendo las 2 listas globales se arreglan todos los módulos a la vez.

Criterio para Ciudad: se agregan todas las comunas oficiales que no están en
la lista, salvo 5 cuya ciudad ya existe con su nombre real:
Santiago (→ "Santiago de Chile"), Aysén (→ "Puerto Aysén"), Natales
(→ "Puerto Natales"), Isla de Pascua (→ "Hanga Roa"), Cabo de Hornos
(→ "Puerto Williams").

## Archivos
- `agregar-a-lista-Comunas.txt` — 2 valores, uno por línea.
- `agregar-a-lista-Ciudad.txt` — 246 valores, uno por línea.
- `comunas-chile-oficial-por-region.csv` — referencia: 346 comunas por región.

## Cómo aplicarlo (la API/MCP no permite editar listas globales)
1. Engranaje (Configuración) → Personalización → **Módulos y campos** →
   pestaña **Conjuntos globales** (Global Sets).
2. Clic en **Comunas** → Editar → **Agregar opciones en masa** → pegar
   `agregar-a-lista-Comunas.txt` → Agregar → Guardar.
3. Lo mismo en **Ciudad** con `agregar-a-lista-Ciudad.txt`.
4. (Opcional) "Ordenar alfabéticamente" antes de Guardar.
5. Verificar en una Cuenta (Editar → Ciudad de Facturac.) que aparezca
   p. ej. "Bulnes"; refrescar la página (F5) si no aparece.
Si Zoho marca valores repetidos, borrarlos del cuadro y continuar.

## Limpieza opcional (no aplicada, pedir OK)
- Valores basura: "Opción 1" / "Opción 2" en Comunas y "Opción 2" en Ciudad.
- Duplicados sin tilde en Comunas (~85 pares: "Nunoa"/"Ñuñoa",
  "Penalolen"/"Peñalolén", etc.) y "Paiguano" mal escrito. Antes de borrar
  hay que reemplazar el valor en los registros que lo usan.
