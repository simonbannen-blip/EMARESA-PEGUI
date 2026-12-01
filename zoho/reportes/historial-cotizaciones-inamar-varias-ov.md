# Historial: cotizaciones que generaron más de una OV (hasta 2026-12-01)

Fuente: todas las Órdenes de Venta del CRM ligadas a una cotización (1.878
cotizaciones con OV, todo el historial disponible).

## Resumen

| UN | Cotizaciones con OV | Con 1 OV | Con 2 OV | Con 3 OV |
|---|---|---|---|---|
| Construcción | 1.027 | 1.027 | 0 | 0 |
| Inamar Izaje | 797 | 744 | 52 | 1 |
| Agroforestal y Jardines | 43 | 43 | 0 | 0 |
| Industria y Ferretería | 10 | 10 | 0 | 0 |

**Solo Inamar Izaje se divide.** En Inamar, 53 de 797 cotizaciones (6,6%)
generaron más de una OV.

## Regla en Inamar (797 cotizaciones cruzadas)

| Líneas distintas hoy | Cotizaciones | OV generadas |
|---|---|---|
| 1 | 744 | 1 |
| 2 | 49 | 2 |
| 3 | 1 | 3 |
| 1 (excepción aparente) | 3 | 2 |

Las 3 "excepciones" no lo son: eran **productos recién creados** que al
momento de confirmar la cotización tenían otra Línea de Negocio (0004 o
"S/I"), y días después la integración les corrigió la línea a 0001/0003.
Al confirmar, la función vio dos líneas distintas y partió en dos OV.

| Cotización | Productos nuevos | Línea al confirmar → línea actual |
|---|---|---|
| 20260702-COT-II10023-1498 | Cable Turboplast 25mm (creado el mismo día) | S/I → 0003 (28-08) |
| 20260819-COT-II10026-1994 | Maniobras cadena 4 ramales 8mm (creadas el mismo día) | 0004 → 0001 (28-08) |
| 20260825-COT-IInull-2059 | Maniobra 10mm SOSH 1mt (creada el mismo día) | 0004 → 0001 (28-08) |

Ojo: la línea de algunos productos cambia sola a "S/I" y vuelve (se ve en
el historial del Cable Turboplast 25mm: 08-10 y 14-10). Si una cotización se
confirma justo en ese momento, se divide sin que el vendedor haya mezclado nada.

## Por mes (Inamar)

| Mes | Cotizaciones con OV | Con varias OV |
|---|---|---|
| 2026-01 | 19 | 1 |
| 2026-02 | 31 | 3 |
| 2026-03 | 38 | 2 |
| 2026-04 | 53 | 2 |
| 2026-05 | 93 | 4 |
| 2026-06 | 94 | 7 |
| 2026-07 | 70 | 2 |
| 2026-08 | 105 | 12 |
| 2026-09 | 112 | 7 |
| 2026-10 | 96 | 7 |
| 2026-11 | 86 | 6 |

## Detalle de las 53 cotizaciones

| Cotización | N° OV | Líneas de los productos (hoy) |
|---|---|---|
| 20260129-COT-II10015-0168 | 2 | 0002,0003 |
| 20260205-COT-II10022-0192 | 2 | 0002,0003 |
| 20260212-COT-II10022-0213 | 2 | 0002,0003 |
| 20260227-COT-II10015-0274 | 2 | 0003,0006 |
| 20260317-COT-II10010-0383 | 2 | 0002,0003 |
| 20260319-COT-II10015-0402 | 2 | 0002,0003 |
| 20260423-COT-II10015-0691 | 2 | 0003,0006 |
| 20260427-COT-II10011-0722 | 2 | 0002,0003 |
| 20260504-COT-II10004-0784 | 2 | 0003,0004 |
| 20260513-COT-II10010-0904 | 2 | 0002,0003 |
| 20260514-COT-II10015-0930 | 2 | 0002,0003 |
| 20260528-COT-II10015-1079 | 2 | 0002,0003 |
| 20260605-COT-II10011-1182 | 2 | 0002,0003 |
| 20260617-COT-II10010-1302 | 2 | 0002,0003 |
| 20260617-COT-II10022-1316 | 2 | 0002,0003 |
| 20260618-COT-II10004-1323 | 2 | 0002,0003 |
| 20260618-COT-II10011-1331 | 2 | 0003,0004 |
| 20260624-COT-II10011-1410 | 2 | 0002,0003 |
| 20260626-COT-II10004-1453 | 2 | 0002,0004 |
| 20260702-COT-II10023-1498 | 2 | 0003 |
| 20260715-COT-II10011-1616 | 2 | 0002,0003 |
| 20260805-COT-II10011-1821 | 2 | 0002,0003 |
| 20260806-COT-II10022-1831 | 2 | 0003,0005 |
| 20260817-COT-II10027-1984 | 2 | 0004,SSTT FICTICIA |
| 20260819-COT-II10015-2003 | 2 | 0003,0004 |
| 20260819-COT-II10026-1994 | 2 | 0001 |
| 20260825-COT-IInull-2059 | 2 | 0001 |
| 20260826-COT-II10028-2070 | 2 | 0001,0002 |
| 20260827-COT-II10011-2101 | 2 | 0002,0003 |
| 20260827-COT-II10015-2088 | 2 | 0002,0003 |
| 20260828-COT-II10028-2105 | 2 | 0001,0002 |
| 20260831-COT-II10011-2112 | 2 | 0002,0003 |
| 20260831-COT-II10028-2119 | 2 | 0001,0002 |
| 20260901-COT-II10027-2134 | 2 | 0002,0003 |
| 20260910-COT-II10028-2269 | 2 | 0001,0002 |
| 20260914-COT-II10027-2299 | 2 | 0002,0003 |
| 20260914-COT-II10028-2300 | 2 | 0001,0002 |
| 20260916-COT-IInull-2317 | 2 | 0002,0003 |
| 20260917-COT-II10028-2333 | 2 | 0001,0002 |
| 20260929-COT-II10015-2461 | 2 | 0002,0003 |
| 20261007-COT-II10011-2553 | 2 | 0002,0003 |
| 20261019-COT-II10028-2661 | 2 | 0001,0002 |
| 20261019-COT-II10028-2672 | 2 | 0001,0002 |
| 20261022-COT-II10029-2726 | 2 | 0002,0003 |
| 20261026-COT-II10029-2762 | 2 | 0002,0003 |
| 20261030-COT-II10004-2852 | 3 | 0002,0003,0004 |
| 20261030-COT-II10028-2849 | 2 | 0001,0002 |
| 20261105-COT-II10026-2923 | 2 | 0001,0002 |
| 20261110-COT-II10011-2960 | 2 | 0002,0003 |
| 20261110-COT-II10011-2964 | 2 | 0002,0003 |
| 20261110-COT-II10011-2967 | 2 | 0002,0003 |
| 20261111-COT-II10011-2991 | 2 | 0002,0003 |
| 20261124-COT-II10004-3141 | 2 | 0002,0003 |
