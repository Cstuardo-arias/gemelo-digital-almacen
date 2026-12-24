# Reporte: Despacho Estado

Segunda página del tablero **"Gemelo Digital - Almacén Central"**, creado en Databricks. Responde una pregunta simple: **¿qué salió de la bodega, para qué cliente y con cuánta anticipación respecto de lo comprometido?**

Todos los datos son simulados: los genera el gemelo digital 3D de este proyecto.

![Página Despacho Estado del tablero Gemelo Digital - Almacén Central](Despacho_estado.png)

## Para qué sirve

- **Volumen:** saber cuántos kilos, pallets y pedidos se han despachado.
- **Cumplimiento:** ver con cuánto adelanto salió cada pedido frente a la hora prometida al cliente.
- **Clientes:** identificar quién concentra los despachos.
- **Productos:** conocer cuáles tienen más salida, como apoyo para la reposición.

## Indicadores principales

| Indicador | Qué significa | En la captura |
|---|---|---:|
| KG Despachados | Suma del peso de todo lo que salió | 119.000 kg |
| Pedidos Despachados | Cantidad de pedidos de clientes que ya salieron | 9 |
| Horas de Adelanto Promedio | En promedio, cuántas horas antes de lo comprometido salieron los pedidos | 38,1 |
| Pallets Total Despachados | Cantidad de pallets que salieron. Un pallet es la plataforma sobre la que se apila y mueve la mercadería | 95 |

> El tablero escribe los miles con coma y los decimales con punto: `119,000` son 119.000 kg (119 toneladas) y `38.1` son 38,1 horas.

## Gráficos

### 1. KG Despachados por Productos

Cada barra es un producto y su altura son los kilos despachados, de mayor a menor. El eje no alcanza a mostrar todos los nombres, por lo que conviene guiarse por los colores de la leyenda.

| Producto | Despachado (kg) | % del total |
|---|---:|---:|
| Harina de canola 1000 kg | 36.000 | 30,3% |
| Harina de almendra 1000 kg | 36.000 | 30,3% |
| Harina de arroz 1000 kg | 26.000 | 21,8% |
| Harina de trigo 1000 kg | 10.000 | 8,4% |
| Harina de trigo 25 kg | 10.000 | 8,4% |
| Harina integral 1000 kg | 1.000 | 0,8% |
| **Total** | **119.000** | **100%** |

Los porcentajes de este documento están calculados a partir de los kilos del reporte y redondeados a un decimal.

### 2. Horas de adelanto por Pedido

Cada barra es un pedido y su altura son las horas de adelanto. El color indica el producto.

Ejemplo: si un pedido estaba comprometido para las 16:00 y salió a las 14:00, tiene 2 horas de adelanto.

El pedido `PED-0008` llega a **293,1 horas** (unos 12 días), mientras que los otros siete tienen barras de muy pocas horas, sin etiqueta con el valor.

### 3. KG Despachados por Fecha de Compromiso

Agrupa los kilos según el día prometido al cliente, que no es necesariamente el día en que salió el camión. El color indica el cliente.

| Fecha de compromiso | Cliente | Despachado (kg) |
|---|---|---:|
| 12-10-2026 | Supermercados del Sur | 55.000 |
| 13-10-2026 | Supermercados del Sur (11.000) y Minimarket Central (3.000) | 14.000 |
| 26-10-2026 | Distribuidora Biobío | 12.000 |
| 27-10-2026 | Distribuidora Biobío | 38.000 |

### 4. Total Kg y Pallet por Clientes

Tabla con el detalle de kilos, pallets y fecha y hora de compromiso, ordenada de la más antigua a la más reciente. Resumida por cliente:

| Cliente | Despachado (kg) | % del total | Pallets |
|---|---:|---:|---:|
| Supermercados del Sur | 66.000 | 55,5% | 66 |
| Distribuidora Biobío | 50.000 | 42,0% | 26 |
| Minimarket Central | 3.000 | 2,5% | 3 |
| **Total** | **119.000** | **100%** | **95** |

## Qué se concluye de esta captura

- **Dos clientes concentran casi todo:** Supermercados del Sur y Distribuidora Biobío suman el 97,5% de los kilos.
- **Tres productos lideran la salida:** las harinas de canola, almendra y arroz suman 98.000 kg, un 82,4% del total.
- **El promedio de adelanto es engañoso:** `PED-0008` lo sube a 38,1 horas. Sin ese pedido, el promedio de los otros siete del gráfico sería de menos de 2 horas (cálculo aproximado).

## Datos por revisar

- **Pallets en cero:** el despacho de 24.000 kg a Distribuidora Biobío, con compromiso el 27-10-2026 a las 12:49, aparece con 0 pallets. Por eso el total de 95 pallets probablemente está por debajo del real.
- **Un pedido sin adelanto visible:** el indicador cuenta 9 pedidos, pero el gráfico de horas de adelanto muestra 8.
- **Adelanto fuera de lo común:** conviene confirmar si las 293,1 horas de `PED-0008` son reales o vienen de una fecha mal registrada.

Estas cifras corresponden solo al momento de la captura; el tablero cambia con cada actualización.

## De dónde salen los datos

```
Gemelo 3D → Google Sheets → Databricks (bronze → silver → gold → dashboard) → este reporte
```

1. El gemelo 3D registra pedidos y despachos en Google Sheets.
2. El Job `Gemelo_Carga_Diaria` lleva esos datos a Databricks, los limpia y los resume. Está programado todos los días a las 14:00 (America/Santiago).
3. El tablero lee tablas ya calculadas del esquema `dashboard`.

El detalle de cada capa está en el [README principal](../README.md).

## Otras páginas del tablero

- [Stock en Almacén](readme_stock_almacen.md)
- **Soporte - Control de Carga**, que no se describe aquí.
