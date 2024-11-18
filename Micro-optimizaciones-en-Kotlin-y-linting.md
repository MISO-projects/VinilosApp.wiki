En la optimización nos enfocamos en identificar y corregir problemas comunes de rendimiento en proyectos de Android, que pudiera presentar nuestra app. Las actividades realizadas se alinearon con los objetivos de mejorar la eficiencia y mantener altos estándares de calidad de código.

## Resultados Obtenidos
### Corrección de Errores de Linters

* Se ajustaron múltiples archivos del proyecto para cumplir con las reglas definidas por los linters.
* Esto mejoró significativamente la coherencia y la legibilidad del código, ayudando al equipo a identificar y solucionar posibles problemas de estilo que podrían complicar el mantenimiento futuro.

### Integración de Ktlint

* Se agregó el complemento ktlint al sistema de compilación del proyecto.
* Esta herramienta automatiza la verificación y el formato del código según los estándares de estilo establecidos, reduciendo errores manuales y promoviendo la uniformidad.

### Actualización del Pipeline de GitHub Actions

* Se modificó el flujo de trabajo en GitHub Actions para incluir un paso dedicado a la ejecución de ktlintFormat.
* Este cambio asegura que cada contribución al repositorio cumpla con los estándares de formato, minimizando errores en las revisiones de código.

### Limpieza de Código

* Se eliminaron importaciones no utilizadas y bloques de código redundantes en varios archivos del proyecto.
* Esto mejoró la capacidad de mantenimiento del proyecto y redujo la complejidad del código, lo que ayuda a prevenir futuros problemas de rendimiento.

### Refactorización Menor

* Se realizaron ajustes en los archivos principales y de pruebas para mejorar la estructura general del código.
* Estas refactorizaciones no alteraron la funcionalidad, pero sí contribuyeron a una mejor organización, facilitando la comprensión y la colaboración en el proyecto.
