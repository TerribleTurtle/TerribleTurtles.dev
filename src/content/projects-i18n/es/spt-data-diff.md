---
title: "SPT Data Diff"
summary: "CLI sin conexión para comparar datos de servidor de Single Player Tarkov y buscar IDs rotos en mods."
disclaimer: "Herramienta comunitaria no oficial para autores de mods de Single Player Tarkov. No está afiliada con Battlestate Games ni con el proyecto SPT, ni respaldada por ellos."
source: "db494eb62bec644bdaa6efa9774b8beba8f63b97fe207b59509488557a2cc1c5"
---

Actualizar un mod de Single Player Tarkov entre versiones de SPT suele implicar revisar miles de registros JSON para ver qué IDs de objetos, misiones, comerciantes o configuración han cambiado. Construí SPT Data Diff para que los autores de mods puedan comprobar sus archivos de código fuente y configuración sin conexión antes de migrar.

Incluye:

- **Comprobación de impacto en mods**: analiza archivos de código fuente y configuración frente a dos instalaciones de SPT (o instantáneas guardadas) para señalar MongoIds de 24 dígitos hexadecimales y claves de configuración eliminados, rotos, reubicados o modificados, con ubicaciones `file:line`, nombres visibles en inglés y valores anteriores y posteriores.
- **Instantáneas compactas**: exporta una base de datos de servidor de SPT a un archivo `.json.gz` de menos de 10 MB para comparar versiones antiguas más adelante sin mantener instalaciones completas en disco.
- **Comparación de datos en nueve secciones**: compara objetos, economía, configuración, ubicaciones, misiones, comerciantes, refugio, parámetros globales y bots, con filtros por sección y categoría padre.
- **Perfiles de seguimiento y salida para CI**: admite perfiles `mod.watch.jsonc`, validación de IDs en una sola instalación y salida en Markdown, JSON, SARIF 2.1.0 y anotaciones de GitHub Actions.

Funciona completamente sin conexión sobre la biblioteca base de .NET 10, sin paquetes de ejecución de terceros. Se centra en datos de servidor de SPT 3.11 a 4.1 (con soporte experimental para Bleeding Edge) y revisa archivos de código fuente y configuración en lugar de DLLs compiladas o firmas de API de C#.
