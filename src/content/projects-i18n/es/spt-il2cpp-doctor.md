---
title: "SPT IL2CPP Doctor"
summary: "CLI complementaria sin conexión y analizadores Roslyn opcionales para mods de cliente IL2CPP de SPT 5.0."
disclaimer: "Herramienta comunitaria complementaria no oficial para autores de mods de Single Player Tarkov. No está afiliada con Battlestate Games, el proyecto SPT ni SP-Tushonka, ni respaldada por ellos."
source: "807e53744a96d2a99736c5c5127afa00cbbf472129a65fce6c964b7c84d97a5a"
---

Los mods de cliente de SPT 5.0 se ejecutan sobre `BepInXDX` e `Il2CppInterop`, y el paquete oficial `SPTushonka.Analyzers.IL2CPP` ya ofrece generación de código y comprobaciones en tiempo de compilación. Construí SPT IL2CPP Doctor como una herramienta complementaria sin conexión y de solo lectura junto a ese entorno oficial para detectar problemas nativos de desvíos IL2CPP y migración antes de iniciar el juego.

Incluye:

- **Inspección de objetivos sin conexión**: lee ensamblados de interoperabilidad locales de SPT 5.0, `MethodAddressToToken.db` y las tablas `.pdata` de `GameAssembly.dll` para informar de RVA nativos compartidos, cobertura de `SharedBodyGuard`, estado de función hoja y llamadores insertados a un salto antes de escribir un parche.
- **Análisis de binarios, manifiestos y código fuente**: revisa manifiestos `.csproj` y `nuget.config`, DLLs compiladas de mods y código fuente en C# en una sola pasada, con salida en texto, Markdown, JSON y SARIF 2.1.0.
- **Migración de SPT 4.1 a 5.0**: compara superficies de API entre versiones y sugiere candidatos de renombrado para símbolos ofuscados `method_N` mediante anclaje por vecinos.
- **Complemento opcional de Roslyn para IDE**: `SptIl2CppDoctor.Analyzers` añade reglas de C# para cubrir huecos, supresores y correcciones opcionales con `Alt+Enter`, y cede automáticamente las reglas coincidentes siempre que el paquete oficial `SPTushonka.Analyzers.IL2CPP` esté activo.

Empieza primero con las herramientas oficiales de `SPTushonka.Analyzers.IL2CPP`; esta herramienta está pensada para complementarlas, no para sustituirlas. La CLI es de solo lectura y nunca inicia el juego, y como SPT 5.0 sigue evolucionando, la herramienta permanece en versión preliminar y no sustituye las pruebas en vivo bajo `BepInXDX`.
