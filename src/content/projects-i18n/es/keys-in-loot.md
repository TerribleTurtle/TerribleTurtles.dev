---
title: "Keys In Loot"
summary: "Mod de servidor para SPT 5.0 que hace encontrables en incursión las 231 llaves y tarjetas intercambiables de Tarkov."
disclaimer: "Mod comunitario no oficial para Single Player Tarkov. No está afiliado con Battlestate Games ni con el proyecto SPT, ni respaldado por ellos."
source: "e4038f325a42dbeed73fdff153ca175a7e727f18367c27aec28045f08aa85504"
---

En Tarkov original, docenas de llaves y tarjetas intercambiables nunca aparecen en contenedores estáticos, las cajas fuertes estándar no sueltan ninguna llave y muchos puntos de aparición sueltos quedan por debajo del 0,3 %. Partiendo del mod original *Keys In Loot (KIL)* de MusicManiac con su permiso (y del trabajo de Solethia para SPT 3.11), mantengo la versión de servidor para SPT 4.1 y 5.0 para que todas las llaves y tarjetas intercambiables puedan encontrarse de forma natural en incursión.

Incluye:

- **Botín adaptativo en contenedores y mundo**: cubre las 231 llaves y tarjetas intercambiables en 15 mapas jugables, ajustando la rareza al nivel del PMC, priorizando llaves del mapa actual, elevando los puntos sueltos más escasos y manteniendo fuera del botín aleatorio las llaves de historia, Terminal y refugio que no se venden en el Flea Market.
- **Preajustes y configuración por llave**: incluye los preajustes `Hardcore`, `Balanced`, `Casual`, `Maniac` y `Custom`, además de anulaciones en `config.user.jsonc` que sobreviven a las actualizaciones para multiplicadores por mapa, bloqueos en el Flea Market o Fence, llaves excluidas y pesos individuales.
- **Ayudas opcionales de búsqueda**: admite enfoque opcional en llaves marcadas en tu lista de deseos de EFT y protección contra mala suerte para llaves de misiones activas, manteniendo intactas las apariciones únicas por incursión y los puntos mixtos de GPU o LedX.
- **Individual y cooperativo FIKA**: se instala solo en el servidor, aísla los perfiles en solitario de forma automática y combina a los miembros activos del escuadrón en sesiones cooperativas de FIKA.

Funciona en el servidor sobre .NET 10 y modifica las tablas de botín en memoria en cada incursión sin escribir datos personalizados en tu partida guardada. Las descargas anteriores para SPT 4.1 y 3.11 siguen disponibles junto a la versión actual de SPT 5.0 en The Forge y GitHub.
