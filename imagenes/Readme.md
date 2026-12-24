# Reporte: Stock en Almacén

Primera página del tablero **"Gemelo Digital - Almacén Central"**, creado en Databricks. Responde una pregunta simple: **¿qué hay hoy en la bodega, cuánto hay y qué vence primero?**

Todos los datos son simulados: los genera el gemelo digital 3D de este proyecto.

![Página Stock en Almacén del tablero Gemelo Digital - Almacén Central](stock_almacen.png)

## Para qué sirve

- **Inventario:** saber cuántos kilos y pallets hay guardados.
- **Rotación:** ver qué producto vence antes, para despacharlo primero (regla FEFO: *primero en vencer, primero en salir*).
- **Compras y reposición:** detectar qué productos tienen poco stock y cuáles concentran el volumen.
- **Confianza en el dato:** comprobar de cuándo es la información antes de decidir.

## Indicadores principales

| Indicador | Qué significa | En la captura |
|---|---|---|
| KG en Bodega | Suma del peso de todo lo almacenado | 224.200 kg |
| Pallets en Bodega | Cantidad de pallets guardados. Un pallet es la plataforma sobre la que se apila y mueve la mercadería | 225 |
| Cantidad de Productos | Cuántos productos distintos tienen stock | 8 |
| Días al Próximo Vencimiento | Días que faltan para que venza lo primero que va a vencer en toda la bodega | 322 |
| Última actualización de Datos | Fecha y hora de los datos que muestra el reporte | 24-12-2026 02:50 |

> El tablero escribe los miles con coma: `224,200` son 224.200 kg, es decir, 224,2 toneladas.

## Gráficos

### 1. Stock Actual (Kg) por Producto

Cada barra es un producto y su altura son los kilos disponibles, de menor a mayor. El color indica la categoría.

| Producto | Categoría | Stock (kg) | % del total |
|---|---|---:|---:|
| Harina de trigo 25 kg | Abarrotes | 55.200 | 24,6% |
| Harina de trigo 1000 kg | Insumos industriales | 48.000 | 21,4% |
| Harina integral 1000 kg | Insumos industriales | 37.000 | 16,5% |
| Aceite de Canola 1000kg | Abarrotes | 24.000 | 10,7% |
| Harina de canola 1000 kg | Insumos industriales | 24.000 | 10,7% |
| Harina de espelta 1000 kg | Insumos industriales | 12.000 | 5,4% |
| Harina hidrolizada | Insumos industriales | 12.000 | 5,4% |
| Harina sin gluten 1000 kg | Insumos industriales | 12.000 | 5,4% |
| **Total** | | **224.200** | **100%** |

Los porcentajes están calculados a partir de los kilos del gráfico y redondeados a un decimal.

### 2. Días para el próximo vencimiento

Muestra cuántos días faltan para el vencimiento más cercano de cada producto. **Mientras más corta la barra, antes hay que despacharlo.**

| Prioridad | Producto | Días a vencer |
|---:|---|---:|
| 1 | Harina de canola 1000 kg | 322 |
| 2 | Harina de espelta 1000 kg | 330 |
| 3 | Harina de trigo 1000 kg | 350 |
| 4 | Aceite de Canola 1000kg | 351 |
| 5 | Harina integral 1000 kg | 354 |
| 5 | Harina de trigo 25 kg | 354 |
| 7 | Harina hidrolizada | 361 |
| 8 | Harina sin gluten 1000 kg | 368 |

Ejemplo: la harina de canola tiene la barra más corta (322 días). Ese mismo número aparece arriba en "Días al Próximo Vencimiento".

### 3. Categorías

El gráfico de anillo reparte los kilos totales entre las dos categorías.

| Categoría | Stock (kg) | Participación | Productos |
|---|---:|---:|---:|
| Insumos industriales | 145.000 | 64,67% | 6 |
| Abarrotes | 79.200 | 35,33% | 2 |

## Qué se concluye de esta captura

- **El stock está concentrado:** tres productos (harina de trigo 25 kg, harina de trigo 1000 kg y harina integral) suman 140.200 kg, un 62,5% del total.
- **No hay vencimientos urgentes:** el más cercano está a 322 días.
- **La harina de canola es la primera en la fila de salida** según FEFO, seguida por la de espelta.
- **Tres productos tienen el menor stock**, con 12.000 kg cada uno: espelta, hidrolizada y sin gluten. Que eso sea poco depende de su demanda, que esta página no muestra.

Estas cifras corresponden solo al momento de la captura; el tablero cambia con cada actualización.

## De dónde salen los datos

```
Gemelo 3D → Google Sheets → Databricks (bronze → silver → gold → dashboard) → este reporte
```

1. El gemelo 3D registra ingresos, movimientos y despachos en Google Sheets.
2. El Job `Gemelo_Carga_Diaria` lleva esos datos a Databricks, los limpia y los resume. Está programado todos los días a las 14:00 (America/Santiago).
3. El tablero lee tablas ya calculadas del esquema `dashboard`.

El detalle de cada capa está en el [README principal](../README.md).

## Otras páginas del tablero

La captura muestra dos pestañas más, que no se describen aquí: **Despacho Estado** y **Soporte - Control de Carga**.
