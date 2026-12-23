---
title: "Loose Brass"
summary: "Mod de servidor para SPT 4.1 y 5.0 que renueva las apariciones sueltas de munición y explosivos en el mundo."
disclaimer: "Mod comunitario no oficial para Single Player Tarkov. No está afiliado con Battlestate Games ni con el proyecto SPT, ni respaldado por ellos."
source: "cabba1300df61bee4b1b004986d9cc3ce074e68daf3479e2786eab9d721dcd03"
---

Las apariciones sueltas de munición en Tarkov original repiten el mismo puñado de paquetes incursión tras incursión. Basándome con su permiso en el mod *BOOBS (Balanced Overhaul Of Bullet Spawns)* de Jehree bajo licencia MIT (`v3.2.1`), publico Loose Brass como una continuación independiente para SPT 4.1 y 5.0 sobre .NET 10 para que los puntos de munición suelta tomen paquetes personalizados equilibrados de todos los calibres jugables, además de granadas, proyectiles de lanzagranadas de 40 mm y bengalas de señalización.

Incluye:

- **Paquetes curados y autodescubiertos**: incluye 186 paquetes curados en 28 calibres para SPT 5.0 (173 en 25 calibres para SPT 4.1) con nuevos IDs deterministas seguros para la partida guardada, y detecta automáticamente calibres jugables, granadas, proyectiles UGL y bengalas de actualizaciones de SPT o mods de armas.
- **Preajustes con escalado por nivel y Classic**: incluye `Balanced`, `Hardcore`, `Abundant`, `Custom` y el preajuste `Classic` de pesos fijos de Jehree, escalando la munición perforante y los explosivos de alto nivel con el nivel del PMC en solitario o del escuadrón activo de FIKA.
- **Límites seguros en el botín del mundo**: modifica únicamente puntos de munición suelta en el mundo, sin tocar contenedores estáticos, puntos de llaves y tarjetas, armeros, equipamiento de bots, comerciantes, misiones ni recetas del refugio, y excluye los paquetes personalizados del Flea Market.
- **Interfaz web y configuración segura ante actualizaciones**: incluye una interfaz web en el Server Information Center (`/loose-brass`) con recarga en vivo en SPT 5.0, guarda los ajustes personales en `config.user.jsonc` con esquemas JSON y mantiene registradas las plantillas de paquetes si se desactiva a mitad de partida para no dañar lo que hay en el alijo.

Todo el mérito del mod original, el catálogo base de 173 paquetes y los pesos del preajuste `Classic` corresponde a Jehree. Las versiones actuales para SPT 5.0 (`2.0.0`) y SPT 4.1 (`1.0.0`) están alojadas en The Forge y GitHub; quienes jueguen en SPT 4.0 deben seguir usando la versión original BOOBS `v3.2.1` de Jehree.
