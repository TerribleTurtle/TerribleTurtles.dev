---
title: "SPT BOOBS"
summary: "Mod de servidor para SPT 5.0 (Balanced Overhaul Of Bullet Spawns) para munición y explosivos sueltos en el mundo."
disclaimer: "Mod comunitario no oficial para Single Player Tarkov. No está afiliado con Battlestate Games ni con el proyecto SPT, ni respaldado por ellos."
source: "357140054b0073665d826d6ff5dc23a989e10582338c3646c9fa26bc6daf9ea6"
---

Las apariciones sueltas de munición en Tarkov original repiten el mismo puñado de paquetes incursión tras incursión. Basándome en el mod *BOOBS (Balanced Overhaul Of Bullet Spawns)* de Jehree bajo licencia MIT (`v3.2.1`), lo porté a SPT 5.0 sobre .NET 10 para que los puntos de munición suelta tomen cajas equilibradas de todos los calibres jugables, además de granadas, proyectiles de lanzagranadas de 40 mm y bengalas de señalización.

Incluye:

- **Munición curada y autodescubierta**: conserva los 173 IDs de caja originales de Jehree en 186 cajas curadas y detecta automáticamente calibres jugables, granadas, proyectiles UGL y bengalas de actualizaciones de SPT o mods de armas.
- **Preajustes con escalado por nivel y Classic**: incluye `Balanced`, `Hardcore`, `Abundant`, `Custom` y el preajuste `Classic` de pesos fijos de Jehree, escalando la munición perforante y los explosivos de alto nivel con el nivel del PMC o del escuadrón activo de FIKA.
- **Límites seguros en el botín del mundo**: modifica únicamente puntos de munición suelta en el mundo, sin tocar contenedores estáticos, puntos de llaves y tarjetas, armeros, equipamiento de bots, comerciantes, misiones ni recetas del refugio.
- **Configuración segura ante actualizaciones**: genera un archivo `config.user.jsonc` comentado con esquemas JSON para ajustes por mapa, calibre y objeto, y mantiene registradas las plantillas de cajas si se desactiva a mitad de partida para no dañar lo que hay en el alijo.

Todo el mérito del mod original, el catálogo curado y los pesos del preajuste `Classic` corresponde a Jehree. Como no he recibido respuesta del autor original sobre volver a publicarlo en The Forge, alojo esta versión para SPT 5.0 únicamente en GitHub.
