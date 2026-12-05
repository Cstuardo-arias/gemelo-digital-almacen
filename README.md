# Gemelo Digital de Almacén Central

Prototipo personal, no comercial, que simula en 3D la operación de una bodega y la conecta con una plataforma de datos: **gemelo 3D → Google Sheets → Databricks → tableros y agente de consulta**.

Lo construí con apoyo de IA para el código. Mi perfil es de datos e IA, no de desarrollo de software, y el foco está en cómo los datos se generan, transforman y consumen. Todos los datos son simulados.

## De qué se trata

El proyecto cubre el ciclo de un centro de distribución: llega un camión, se descarga, pasa control de calidad, se ubica en racks, se reciben pedidos y se despacha. Cada paso genera datos que después se analizan.

```
Gemelo 3D (HTML)
      │  Apps Script (web app)
      ▼
Google Sheets
      │  Notebook + Job diario
      ▼
Databricks: bronze → silver → gold → dashboard
      │
      ├── Tablero "Gemelo Digital - Almacén Central"
      └── Agente de Genie "Almacén Central - Consulta"
```

## 1. Gemelo digital 3D (`index.html`)

Aplicación web de una sola página con dos modos: **Producción** (ingreso por órdenes de transporte) y **Simulación** (operación automática, con velocidad de 1x a 300x).

### Bodega
- Racks en filas A–Z con módulos del 1 al 20, agrupados en 3 sectores.
- Zona de calidad separada (CAL1–CAL12), rampas de recepción, inspección y despacho.
- Camiones, montacargas e inspectores animados.
- Vistas con etiquetas, mapa de calor del tráfico de montacargas, zonas ABC, giro, zoom y buscador.

### Funciones por pestaña

| Pestaña | Qué hace |
|---|---|
| Órdenes OT | Ingreso de camiones con uno o varios materiales, campos obligatorios (nombre, tipo, cantidad, peso, vencimiento), control de calidad e historial |
| Ventas y despacho | Pedidos de clientes, reserva de stock, carga de camión, salida e historial. Sale primero lo que vence antes (FEFO) |
| Movimientos internos | Traslado de pallets rack a rack, rack a CAL y CAL a rack, con historial |
| Stock | Stock por producto, comprometido y vencimientos |
| Demanda | Historial de pedidos y reposición sugerida |
| Dashboard | Indicadores, pronóstico y conteo cíclico |
| Asistente | Preguntas en lenguaje natural |
| Racks | Configuración, capacidad, límites de carga y slotting ABC |
| Operación | Flujo de pallets, alertas, indicadores y colas en vivo |
| Escenario | Cambio de recursos y demanda, y comparación de escenarios |
| Datos | Conexión con Google Sheets, guardado, importación de OT (Excel/CSV) y exportación a Excel |

### Reglas de negocio
- **Control de calidad:** antes de ubicar, se aprueba o se rechaza (total o por cantidad) con motivo escrito. Lo rechazado va a la zona CAL.
- **Código de producto:** se genera solo, secuencial y único por material. Una tabla de alias resuelve nombres mal escritos.
- **Despacho:** FEFO y, a igual vencimiento, FIFO.

## 2. Dashboard dentro del gemelo

- **Recepción:** tiempo de descarga, daño en recepción y exactitud.
- **Inventario:** precisión, rotación, ocupación y días de inventario.
- **Despacho y productividad:** OTIF, fill rate, ciclo del pedido, productividad y recorrido de montacargas.
- **Pronóstico:** ocupación proyectada a 8 horas.
- **Conteo cíclico:** detecta y corrige diferencias de ubicación.

## 3. Asistente (chat) del gemelo

Responde sobre espacio disponible, stock, vencimientos, último ingreso y despacho, pedidos abiertos, cuellos de botella, ocupación y KPI fuera de meta.

- En la versión web o local funciona **sin IA**: reconoce preguntas frecuentes y responde con los datos de la planta.
- Publicado como artefacto en Claude usa un modelo de IA con herramientas para buscar espacio, inventario y vencimientos.

## 4. Google Sheets (origen de datos)

El Sheet actúa como base transaccional del gemelo, conectado por Apps Script. Guarda inventario, OT, despachos, productos, alias, calidad, movimientos, configuración y KPI. Los datos se cruzan por **código de producto**, no por nombre.

## 5. Databricks (Free Edition)

### Cómo evolucionó
1. Primera versión: catálogo `warehouse` con todo en el esquema `default` y un modelo estrella (dimensiones, hechos, snapshot diario de inventario, movimientos y lotes).
2. Se rehízo desde cero con una arquitectura medallón más clara, separada en los esquemas `bronze`, `silver` y `gold`. El modelo de hechos y dimensiones quedó solo dentro de `gold`.

Google Sheets se mantuvo como puente, así el gemelo 3D no depende de Databricks.

### Capas
| Esquema | Contenido |
|---|---|
| `bronze` | Datos tal como llegan del Sheet, cargados por el notebook `Cargar_Sheet_Bronze` |
| `silver` | Datos limpios y estandarizados; incluye la tabla de productos (tarea `silver_producto`) |
| `gold` | 7 tablas de negocio: inventario, OT, despachos y KPI, entre otras. Responden preguntas como "¿qué hay hoy en la bodega?" |
| `dashboard` | Tablas precalculadas para el tablero |

- Cada tabla se construye con su propia consulta SQL guardada.
- Los datos se cruzan en todas las capas por código de producto (P001–P009).

### Orquestación
Job `Gemelo_Carga_Diaria`: una tarea por tabla, desde la carga del Sheet hasta las tablas del tablero, programado todos los días a las 14:00 (America/Santiago).

### Gobierno y documentación
- Todas las tablas bronze, silver, gold y dashboard tienen comentarios en lenguaje simple, para alguien que recién llega.
- Etiqueta gobernada `capa` a nivel de tabla.
- Etiqueta gobernada `rol_columna` a nivel de columna: `identificador`, `categoria`, `medida`, `fecha` y `descripcion`.

## 6. Tableros

- **Databricks "Gemelo Digital - Almacén Central":** páginas de **Stock** y **Despachos**, alimentadas por el esquema `dashboard`, cuyas tablas se actualizan como tareas del Job.
- **Power BI:** la primera etapa del proyecto exploró la conexión Google Sheets + Power BI desde el análisis de datos.

## 7. Agente de Genie

**"Almacén Central - Consulta"** responde en lenguaje natural sobre las 7 tablas gold y cruza la información por código de producto. Se definió un solo agente para todo lo del almacén: consultas, KPI, anomalías, reposición y calidad de datos.

## Cómo probarlo

Abre `index.html` en el navegador (requiere internet para cargar la librería 3D y las fuentes). La conexión con Google Sheets es opcional y usa tu propia implementación de Apps Script.

## Próximos pasos

- Segundo tablero de control de cargas (cantidad de datos por fecha y otras comprobaciones).
- Reducir la duración del Job diario.
- Modelo de regresión logística para predecir riesgo de vencimiento, ligado a FEFO y rotación ABC.
- Chatbot por WhatsApp (posiblemente con n8n) para consultar el agente.
- Modelo estrella ampliado y más KPI.
- Mejoras al 3D: reubicar secciones y sincronizar el reloj con la hora real.

## Qué demuestra

Modelado de datos, pipelines y orquestación, gobierno y calidad de datos, visualización y una primera capa de IA aplicada a logística y cadena de suministro.
