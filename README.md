# Historial de Multas SIMIT

Análisis de datos de multas de tránsito registradas en el SIMIT, desde la extracción por API en [datos.gov.co](https://www.datos.gov.co) hasta un dashboard en Power BI.

## Objetivo

Extraer, limpiar y analizar el historial de multas para identificar patrones y presentarlos de forma visual.

## Flujo del proyecto


API de datos.gov.co  ->  Databricks (tablas Delta)  ->  Limpieza  ->  Análisis estadístico  ->  Power BI


1. **Extracción:** consulta del conjunto de datos a través de la API de datos.gov.co.
2. **Almacenamiento:** carga de la información en tablas Delta.
3. **Limpieza:** preparación y depuración de los datos.
4. **Análisis:** análisis estadístico en el notebook.
5. **Visualización:** dashboard en Power BI.

## Tecnologías

- Databricks
- Delta Lake
- API de datos abiertos (datos.gov.co)
- Power BI

## Estructura del repositorio

```
.
├── notebooks/
│   └── Historial_de_Multas_SIMIT.ipynb
├── img/
│   └── dashboard.png
└── README.md
```

## Dashboard

![Dashboard de multas SIMIT](img/dashboard.png)

## Hallazgos

- Antioquia es el departamento con más registros, seguido de Bogotá D.C. y Valle del Cauca.
- Por ciudad, Bogotá ocupa el primer lugar, seguida de Medellín y Cali.
- Hay más multas sin pagar que pagadas.

Para explorarlo, descarga el archivo `.pbix` desde [Releases](../../releases/latest) y ábrelo con Power BI Desktop.

## Cómo ejecutar

1. Clona el repositorio.
2. Importa `notebooks/Historial_de_Multas_SIMIT.ipynb` en tu espacio de trabajo de Databricks.
3. Ejecuta las celdas en orden.
4. Abre en Power BI Desktop el archivo `.pbix` descargado de Releases.

## Fuente de datos

Datos abiertos publicados en [datos.gov.co](https://www.datos.gov.co).

## Autor

Samuel Zapata Correa, estudiante de Ingeniería de Software, I.U. Pascual Bravo.
GitHub: [@samuel-311-ui](https://github.com/samuel-311-ui)
