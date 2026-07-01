
# Entrada de Blog: De la Limpieza Manual a la Automatización con Power Query

## Contexto
Durante el cursado de la carrera, trabajé en un proyecto de análisis de ventas y stock. El objetivo era centralizar reportes mensuales que provenían de distintas sucursales para consolidar un tablero de control unificado.

## Problema
Al recibir los archivos de Excel de cada sucursal, me encontré con un escenario caótico: columnas con nombres distintos para el mismo dato, formatos de fecha inválidos, filas vacías y registros duplicados. Inicialmente, intenté limpiar los datos de forma manual abriendo cada archivo en Excel. Este enfoque manual me demandaba horas de trabajo repetitivo, era propenso a errores humanos y volvía el modelo de datos lento e ineficiente. El verdadero desafío técnico apareció cuando los reportes superaron las 50.000 filas y Excel empezó a colapsar, obligándome a buscar una solución escalable.



## Acciones (Post-Mortem Constructivo)
Para solucionar este cuello de botella sin asignar culpas al desorden de los archivos de origen, decidí implementar un flujo de trabajo automatizado utilizando Power Query y optimizando los pasos mediante el Lenguaje M.

* **Análisis de Causa Raíz:** El problema no era la cantidad de datos, sino la falta de una estructura estandarizada en el origen y la ineficiencia de procesarlos manualmente.
* **Automatización del Proceso:** Diseñé una consulta que apunta directamente a la carpeta contenedora de los archivos. Implementé funciones en Lenguaje M para unificar los nombres de las columnas, filtrar filas vacías de manera dinámica y transformar los tipos de datos en un solo flujo.
* **Optimización Técnica:** Investigué el concepto de Query Folding (Plegado de consultas) para asegurar que las transformaciones se procesaran de la forma más eficiente posible en el motor de origen.

## Aprendizajes
Este desafío transformó mi enfoque. Aprendí que la limpieza de datos (Data Wrangling) no debe ser un esfuerzo artesanal y repetitivo, sino un proceso de ingeniería automatizado y auditable. El uso del Lenguaje M me demostró que entender el código detrás de la interfaz gráfica de Power Query te da el control total sobre la eficiencia de los modelos.

