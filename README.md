# Cigaleitor

Juego web para móvil y ordenador, hecho e ideado por Miguel de la Torre.

**Jugar:** https://madelats.github.io/cigaleitor/

Esquiva a los enemigos o acaba con ellos. Cada 20 segundos sube el nivel y cada tres niveles llega un jefe distinto; al acabar con él cambia el mundo y salen enemigos nuevos. Hay combos, poderes, lluvias de monedas y un ranking público semanal e histórico.

| Acción | Móvil | Teclado |
| --- | --- | --- |
| Moverse | Botones o deslizar el dedo | Flechas o WASD |
| Atacar | Botón Atacar o tocar el tablero | Espacio |
| Pausa | Botón de pausa | P |

El juego está en `index.html`, sin dependencias. `manifest.webmanifest` y `sw.js` permiten instalarlo y jugar sin conexión. El ranking público usa Firestore; las partidas con las reglas actuales llevan el prefijo `v2-` en su identificador, y las anteriores se muestran en la pestaña Clásico.

Versión web de la aplicación original en C# y WPF (Interfaces Gráficas de Usuario 2014, Universidad de Salamanca).
