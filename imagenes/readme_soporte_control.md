# Reporte: Soporte - Control de Carga

Tercera página del tablero **"Gemelo Digital - Almacén Central"**, creado en Databricks. No habla del negocio, sino de la salud de los datos. Responde una pregunta simple: **¿los datos llegaron completos y se puede confiar en los otros reportes?**

Todos los datos son simulados: los genera el gemelo digital 3D de este proyecto.

![Página Soporte - Control de Carga del tablero Gemelo Digital - Almacén Central](Soporte_control.png)

## Para qué sirve

- **Detectar pérdidas:** comprobar que ninguna fila desaparece al limpiar los datos.
- **Vigilar la carga diaria:** ver si la cantidad de filas sube, baja o se detiene de un día a otro.
- **Controlar la calidad:** encontrar registros incompletos, por ejemplo una orden sin fecha.
- **Dar soporte:** saber en qué tabla y en qué capa buscar cuando un número no cuadra.

## Conceptos para entenderlo

| Término | Qué significa |
|---|---|
| Fila | Un registro de una tabla. Ejemplo: en inventario, cada fila es un pallet guardado |
| `bronze` | Primera capa: los datos tal como llegan de Google Sheets |
| `silver` | Segunda capa: los mismos datos, limpios y ordenados |
| `gold` | Tercera capa: tablas listas para responder preguntas de negocio |
| OT | Orden de transporte: registra el ingreso de un camión con mercadería |
| KPI | Indicador que mide el desempeño de la bodega |

## Indicadores principales

| Indicador | Qué significa | En la captura |
|---|---|---:|
| Filas perdidas en la limpieza | Filas que estaban en `bronze` y no llegaron a `silver`. Lo esperado es 0 | 0 |
| Historial Inventario | Fecha y hora del último registro del historial de inventario | 24-12-2026 02:50 |

## Gráfico y tablas

### 1. Filas por día y capa

Muestra cuántas filas tenía cada capa en cada día registrado. Las líneas de `bronze` y `silver` están una encima de la otra porque tienen la misma cantidad; por eso parece que solo hay dos líneas.

| Período en el gráfico | `bronze` y `silver` | `gold` |
|---|---:|---:|
| 25-10-2026 | 303 | 47 |
| 30-10-2026 | 469 | 71 |
| Desde el 31-10-2026 | 470 | 71 |
| Desde el 29-11-2026 | 472 | 71 |

Cómo leerlo: una línea estable o que sube de a poco es normal. Una caída brusca, o una separación entre `bronze` y `silver`, es señal de que algo falló.

### 2. Bronze vs Silver

Compara, tabla por tabla, las filas antes y después de la limpieza. Si la diferencia es 0, el estado es `OK`.

| Tabla | Qué guarda | `bronze` | `silver` | Diferencia | Estado |
|---|---|---:|---:|---:|---|
| configuracion | Parámetros de la bodega | 26 | 26 | 0 | OK |
| despachos | Pedidos que salieron | 9 | 9 | 0 | OK |
| inventario | Pallets guardados | 225 | 225 | 0 | OK |
| kpi | Indicadores de desempeño | 187 | 187 | 0 | OK |
| ot | Órdenes de transporte | 25 | 25 | 0 | OK |
| **Total** | | **472** | **472** | **0** | |

### 3. Control de Calidad

Cuenta los registros con un problema conocido. Lo esperado es 0.

| Control | Qué busca | Valor | Estado |
|---|---|---:|---|
| OT Sin Fecha de Ingreso | Órdenes de transporte sin la fecha en que ingresaron | 0 | OK |
| Despachos sin categorias | Despachos sin una categoría de producto asignada | 0 | OK |

### 4. Inventario - Última Carga

Sigue la tabla de inventario por las tres capas.

| Capa | Filas |
|---|---:|
| `bronze` | 225 |
| `silver` | 225 |
| `gold` | 8.709 |

Que `gold` tenga muchas más filas **no es un error**: guarda el historial, es decir, una foto del inventario por cada carga, mientras que las otras dos capas solo tienen la foto actual.

### 5. Filas por Tablas en la Última Carga

Lista todas las tablas de cada capa con su cantidad de filas. Las de `bronze` y `silver` son las mismas del punto 2. De `gold` se alcanzan a ver estas; para el resto hay que bajar en el tablero:

| Tabla `gold` | Qué guarda | Filas |
|---|---|---:|
| clientes | Clientes que reciben pedidos | 3 |
| despacho | Pedidos despachados | 9 |
| fecha | Calendario, con una fila por día | 1.461 |
| inventario | Historial del inventario | 8.709 |

## Qué se concluye de esta captura

- **La limpieza no pierde datos:** las 472 filas de `bronze` llegaron completas a `silver`.
- **Los dos controles de calidad están en orden**, sin registros con problemas.
- **Los reportes coinciden entre sí:** las 225 filas de inventario son los 225 pallets de [Stock en Almacén](readme_stock_almacen.md), y los 9 despachos son los 9 pedidos de [Despacho Estado](readme_despacho_estado.md).
- **El volumen está estable:** desde el 31-10-2026 las filas casi no cambian.

## Datos por revisar

- **El gráfico termina antes que la última carga:** su último punto está cerca del 06-12-2026, pero el historial de inventario llega al 24-12-2026. Conviene revisar si faltan registros o si el gráfico no se actualizó.
- **Días sin registro:** el eje de fechas se salta algunos días, por ejemplo entre el 6 y el 11 de noviembre.
- **`gold` no cuadra entre el gráfico y la tabla:** el gráfico muestra 71 filas, pero solo el inventario histórico tiene 8.709. Es probable que el gráfico deje fuera el historial y el calendario; falta confirmarlo.

Un estado `OK` indica que los datos llegaron completos, no que cada valor sea correcto. Por ejemplo, el despacho con 0 pallets descrito en [Despacho Estado](readme_despacho_estado.md#datos-por-revisar) no lo detecta ninguno de estos controles.

Estas cifras corresponden solo al momento de la captura; el tablero cambia con cada actualización.

## De dónde salen los datos

```
Gemelo 3D → Google Sheets → Databricks (bronze → silver → gold → dashboard) → este reporte
```

El Job `Gemelo_Carga_Diaria` está programado todos los días a las 14:00 (America/Santiago). Esta página compara la cantidad de filas de las capas por las que pasan los datos.

El detalle de cada capa está en el [README principal](../README.md).

## Otras páginas del tablero

- [Stock en Almacén](readme_stock_almacen.md)
- [Despacho Estado](readme_despacho_estado.md)
