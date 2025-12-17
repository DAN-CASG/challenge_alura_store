# **Análisis de Venta de Tienda: Challenge Alura**

## **Propósito del Proyecto**

El objetivo principal de este proyecto es realizar una auditoría de datos sobre el rendimiento de cuatro tiendas. A través de un análisis cuantitativo, buscamos identificar la unidad de negocio apata para la venta. El capital liberado por la venta de dicha tienda permitirá al inversionista, el Sr. Juan, financiar nuevas oportunidades de negocio y optimizar su rentabilidad global.

## Estructura del Proyecto

El proyecto está organizado en un flujo lógico de análisis de datos dentro de un entorno de Google Colab:

* **Datos**: Importación de librerías (`Pandas`, `Matplotlib`, `NumPy`) y carga de los datasets de las cuatro tiendas.
* **Cálculos**: Procesamiento de ingresos totales, calificaciones promedio, etc.
* **Visualización**: Generación de 3 tipos de gráficos para facilitar la interpretación de datos.
* **Informe Estratégico**: Conclusión y recomendación final de venta basada en los hallazgos.

## Gráficos e Insights Obtenidos
El análisis se sustenta en visualizaciones clave que proporcionan los siguientes "insights":

1.  **Ingresos Totales (Barras)**: Identifica qué tienda genera la menor facturación, detectando el "eslabón débil" financiero.

2.  **Ventas por Categoría (Barras Agrupadas)**: Revela en qué categorías (como Muebles o Electrónicos) una tienda está perdiendo competitividad frente a las demás.

3.  **Calidad del Servicio (Dot Plot)**: Compara la calificación promedio de los clientes contra una meta mínima de calidad para medir el riesgo reputacional.

## Instrucciones de Ejecución
Para replicar este análisis, siga estos pasos:

1.  **Entorno**: Descargue y abra el archivo en Google Colab.
2.  **Dependencias**: Asegúrese de ejecutar la primera celda para importar las librerías necesarias. No se requiere instalación local si se usa Colab.
3.  **Archivos**: Cargue los archivos CSV correspondientes a `tienda`, `tienda2`, `tienda3` y `tienda4` en la sección de archivos del entorno.
4.  **Ejecución**: Seleccione "Entorno de ejecución" > "Ejecutar todas". Los gráficos e informes se generarán automáticamente al final del notebook.

---
*Desarrollado como parte del desafío Alura Store para el análisis profesional de datos.*