Gemelo Digital de Almacén Central

Qué es:
Un prototipo personal, no comercial, de gemelo digital 3D de una bodega. Simula la operación de un almacén de punta a punta y conecta esa operación con una arquitectura de datos moderna. Lo construí con apoyo de IA para el código. Mi perfil es de datos e IA, no de desarrollo de software, y el foco del proyecto está en cómo fluyen, se transforman y se consumen los datos.

Capa 1: el gemelo 3D (HTML)

Es una aplicación web de una sola página que representa la bodega en tres dimensiones:

Estructura: racks con módulos del 1 al 20 por fila (filas A–Z) y una zona de calidad separada (CAL1–CAL12).
Órdenes de trabajo (OT): recepción de camiones con campos obligatorios (nombre, tipo, cantidad, peso y vencimiento).
Control de calidad: una tabla posterior a la descarga, antes de ubicar. Permite rechazar total o parcialmente con un motivo escrito. Los pallets rechazados pasan a la zona de calidad.
Productos: el código se genera solo, de forma secuencial y única por material. Hay una tabla de alias para nombres mal escritos.
Ventas y despachos: salida de mercadería y su historial.

Capa 2: origen de datos (Google Sheets)

El Sheet funciona como base transaccional del gemelo. Se conecta por Apps Script (web app), con pestañas como Inventario, Despachos, Productos, Alias y Calidad. Los datos se cruzan por código de producto (P001–P009) y no por nombre, así el nombre es solo una etiqueta.

Capa 3: plataforma de datos (Databricks)

Los datos pasan a Databricks, donde los trabajo con arquitectura medallón:

Bronze: carga directa del Sheet, mediante un notebook.
Silver: datos limpios y estandarizados, con el código de producto como llave.
Gold: tablas de negocio (inventario, OT, despachos y KPI) que responden preguntas como “¿qué hay hoy en la bodega?”.
Esquema dashboard: tablas precalculadas para los tableros.

La carga la orquesta el Job Gemelo_Carga_Diaria, con una tarea por tabla y ejecución diaria a las 14:00 (hora de Santiago). Además, las tablas están documentadas con comentarios y etiquetas gobernadas (capa a nivel de tabla y rol_columna a nivel de columna) para dar calidad de datos y trazabilidad.

Capa 4: consumo
Tablero “Gemelo Digital - Almacén Central”, con páginas de Stock y Despachos.
Agente de Genie “Almacén Central - Consulta”, que responde en lenguaje natural sobre las tablas gold.
Segundo tablero de control (en preparación), con la cantidad de datos cargados por fecha y otras comprobaciones.
En construcción o planificado
Modelo de machine learning (regresión logística) para predecir el riesgo de vencimiento de pallets, vinculado a FEFO y a la rotación ABC. Es una demostración sobre datos simulados.
Reducir el tiempo del Job diario (hoy ~5 minutos).
Sistema 3D de 6 silos de aceite de pescado, con descarga de camiones, por ahora solo como diseño.
Posible chatbot por WhatsApp (con n8n) para consultar el agente.
Mejoras al 3D: reubicar secciones entre pestañas y sincronizar el reloj de la simulación con la hora real.
Qué demuestra

Modelado de datos, diseño de pipelines y orquestación, gobierno y calidad de datos, visualización y una primera capa de IA, todo sobre un caso de logística y cadena de suministro.
