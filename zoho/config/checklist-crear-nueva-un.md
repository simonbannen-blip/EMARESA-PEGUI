# Checklist: crear una Unidad de Negocio (UN) nueva y sus derivados

Estimación pedida el 2026-12-09. Hacerlo primero en **Sandbox** y después en **Producción**.

## Qué cuelga hoy de cada UN (relevado en el CRM en vivo)

UN existentes (11): Inamar Vapor, Agroforestal y Jardines, Construcción, Industria y
Ferretería, Rental, Inamar Izaje, Ferretek, Ematerra, Maktotal, TODAS LAS UN, Emaresa.

Módulos que apuntan a Unidades de Negocio:

| # | Módulo / elemento | Qué hay que cargar para la UN nueva | Carga |
|---|---|---|---|
| 1 | Unidades de Negocio | El registro de la UN | Manual, 1 registro |
| 2 | Funcionalidades Cotizador por UN | Qué funciones del cotizador tiene la UN (hoy entre 3 y 27 por UN) | Clonar de una UN parecida |
| 3 | Líneas por UN | Líneas de negocio que vende | Masivo (Excel) |
| 4 | Vendedores por UN / por LN | Vendedores que la atienden | Masivo |
| 5 | Sucursales | Sucursales habilitadas | Masivo |
| 6 | Descuentos por UN (Listas de Precios) | Lista(s) de precios / descuentos | Masivo |
| 7 | Productos ↔ UN | Qué productos vende la UN | Masivo (puede ser grande) |
| 8 | Stock | Stock por UN/bodega (normalmente viene del ERP) | Integración |
| 9 | Líneas de Crédito / Cartera de Clientes / Segmentos de Cuentas | Por cliente-UN | Masivo o lo trae el ERP |
| 10 | Regiones Woocommerce | Solo si vende online | Manual |

Configuración (no son datos, hay que tocarla a mano en Ajustes):

- **Roles y Perfiles** (Gerente de UN, vendedores) y **reglas de compartir** por UN.
- **Plan de acción (Blueprint)** de Oportunidades y Cotizaciones: transiciones con criterio por UN
  (ej. las exclusivas de Construcción o Ferretek).
- **Procesos de aprobación** por UN (precio mínimo, descuento, monto).
- **Reglas de flujo de trabajo** con criterio por UN (avisos, correos, recordatorios).
- **Funciones Deluge / Client Scripts** con nombres o IDs de UN escritos a mano en el código
  (en el Sandbox los IDs son distintos a Producción — revisar).
- **Plantillas** de Cotización / OV (logo, datos, IVA) si la UN tiene formato propio.
- **Cotizador (Creator)** y **integración ERP**: que la UN nueva exista y viaje con el código correcto
  (esto depende del proveedor).
- Vistas, Informes y Paneles filtrados por UN.

## Orden recomendado

1. Definir con negocio: a qué UN existente "se parece" (se usa de molde).
2. Sandbox: crear UN → clonar funcionalidades → cargas masivas → roles/perfiles →
   blueprint/aprobaciones/flujos → probar una oportunidad y una cotización de punta a punta.
3. Pedir al proveedor (Creator/ERP) que la habilite en su lado.
4. Producción: repetir. Los **datos** (pasos 1–10) no viajan con el despliegue del Sandbox:
   hay que volver a cargarlos en Producción.

## Estimación

| Etapa | Tiempo |
|---|---|
| Relevamiento / definición con negocio | 0,5–1 día |
| Sandbox (config + datos + pruebas) | 2–4 días |
| Proveedor (Creator / ERP) | depende de ellos, típicamente 1–2 semanas |
| Producción (repetir + validar con usuarios) | 1–2 días |
| **Total trabajo propio** | **~4–7 días hábiles**; calendario real **2–3 semanas** por el proveedor |
