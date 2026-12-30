# SIMIT_Multas

Historial de Multas SIMIT

Análisis de datos de multas de tránsito registradas en el SIMIT, desde la extracción por API en datos.gov.co hasta un dashboard en Power BI.

Objetivo

Extraer, limpiar y analizar el historial de multas para identificar patrones y presentarlos de forma visual.

Flujo del proyecto
API de datos.gov.co  ->  Databricks  ->  Limpieza  ->  Análisis estadístico  ->  Power BI
Extracción: consulta del conjunto de datos a través de la API de datos.gov.co.
Almacenamiento: carga de la información en tablas Delta.
Limpieza: preparación y depuración de los datos.
Análisis: análisis estadístico en el notebook.
Visualización: dashboard en Power BI.
Tecnologías
Databricks
API de datos abiertos (datos.gov.co)
Power BI
Estructura del repositorio
.
├── notebooks/
│   └── Historial_de_Multas_SIMIT.ipynb
├── img/
│   └── dashboard.png
└── README.md
Dashboard

Dashboard de multas SIMIT

Para explorarlo, descarga el archivo .pbix desde Releases y ábrelo con Power BI Desktop.

Cómo ejecutar
Clona el repositorio.
Importa notebooks/Historial_de_Multas_SIMIT.ipynb en tu espacio de trabajo de Databricks.
Ejecuta las celdas en orden.
Abre en Power BI Desktop el archivo .pbix descargado de Releases.
Fuente de datos

Datos abiertos publicados en datos.gov.co.
