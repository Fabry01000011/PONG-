# PONGLEX

PONGLEX combina el arcade clásico de PONG con la energía electrónica de Skrillex. Es un juego ligero para navegador, hecho con HTML, CSS y JavaScript vanilla; no necesita dependencias ni proceso de build.

## Jugar

[Abrir PONGLEX en GitHub Pages](https://fabry01000011.github.io/PONGLEX/)

## Ejecutar

Descarga o clona el repositorio completo y abre `PONG.html` en un navegador moderno. Mantén [PONGLEX-logo.png](./PONGLEX-logo.png) y [1 Hour Skrillex.mp3](./1%20Hour%20Skrillex.mp3) en la misma carpeta que `PONG.html`; el logo se muestra en el banner y el reproductor integrado usa el MP3 como fuente principal de música y del visualizador.

## Controles

- Jugador 1: `W` / `S`.
- Jugador 2: `↑` / `↓` o `I` / `K`.
- Tiro fuerte: `D` para P1; `J` o `←` para P2.
- Pausa: `Space`.
- Reinicio: pulsa `R` y vuelve a pulsar `R` para confirmar; `Esc` abre o cierra la selección de modo. Si hay un reinicio pendiente, `Esc` lo cancela; en el menú flotante, primero lo cierra.
- Pantalla completa: `F` o el botón de fullscreen en MENU.
- Móvil: elige el modo en MENU y toca la cancha para iniciar, reanudar o volver a jugar; arrastra tu lado para mover la paleta. La cancha y los textos se mantienen en horizontal; los power-ups cargados aparecen como botones circulares flotantes y semitransparentes, apartados de las paletas. El botón Retry dentro de MENU reinicia la partida y vuelve al juego.
- Antes de jugar, selecciona el modo y pulsa **Start game** en la cancha. El título se oculta en pantalla completa.

En pantallas de escritorio, la cancha ocupa el área principal y MENU queda fijo a la izquierda. El botón flotante MENU aparece solo en móviles y en pantalla completa. El menú agrupa la información, los ajustes de juego y los visuales en secciones desplegables.

La interfaz incluye un selector **English / Español** en MENU y recuerda el idioma elegido en ese navegador.

## Modos

- **1 Player**: juega contra la CPU; selecciona dificultad Easy, Medium o Hard.
- **2 Players**: dos jugadores en el mismo dispositivo.
- **Two Hands**: una persona controla ambas paletas; la ronda termina cuando la pelota se escapa y el contador registra los golpes consecutivos.

Las partidas son al mejor de 5 o al mejor de 7 juegos. Cada juego se disputa a 5 puntos.

## Ajustes y power-ups

En **Gameplay setting** puedes cambiar el formato de partida, la dificultad, la velocidad y el tamaño de la pelota; los cambios se aplican al iniciar o reiniciar la partida. Cada velocidad (Lenta, Normal y Rápida) tiene su propio rango mínimo y máximo, y la pelota acelera suavemente entre ambos al rebotar en las paletas. **Large** es un 50% mayor. **Info** reúne los controles y power-ups; **Ranking** muestra el resultado más reciente para cada combinación de modo, dificultad, velocidad y tamaño; **Visual setting** contiene la música y el visualizador.

El visualizador usa **Pulse** y calidad **ULTRA** (1080p / 144 FPS por defecto en escritorio; 720p / 60 FPS en móvil), con **Intensity 1.2** y **Sensitivity 0.8** calibradas para el MP3 local. **Grid** dibuja un sol sunset con franjas y resplandor reactivo a la música; las líneas cercanas al sol tienen un brillo difuminado y la retícula synthwave en perspectiva se desplaza hacia el jugador. La fuente principal es el archivo local [1 Hour Skrillex.mp3](./1%20Hour%20Skrillex.mp3): pulsa **Play** en el reproductor para escuchar y analizarlo. Si aún no se ha pausado manualmente, el MP3 comienza automáticamente al terminar la cuenta regresiva de la primera partida. **Tab / screen** y el micrófono están disponibles como fuentes alternativas; al elegir **Tab / screen** se abre el selector del navegador y debes habilitar compartir el audio de la pestaña. Desactivar el visualizador detiene el análisis, pero no la reproducción del MP3.

La playlist integrada de YouTube Music se encuentra plegada como opción secundaria en **Visual setting**.

Cada punto concedido añade un segmento a la carga del jugador, hasta seis. Cada power-up consume dos segmentos:

- **SLOW** dura 10 segundos y reduce la velocidad solo mientras el balón se acerca a la paleta afectada; tras el rebote vuelve a la velocidad normal.
- **STRONG** consume dos segmentos y potencia un 50% el próximo tiro del jugador; la paleta brilla hasta golpear y la velocidad vuelve a la normal cuando el rival defiende.
- P1: `Z` / `1` BIG, `X` / `2` SLOW, `C` / `3` MINI, `D` STRONG.
- P2: `7` BIG, `8` SLOW, `9` MINI, `J` / `←` STRONG.
- Two Hands: `Z` / `1` BIG y `X` / `2` SLOW afectan a ambas paletas; `D` arma STRONG para P1 y `J` / `←` para P2; cada cuatro golpes añade un segmento.

Los récords y el ranking se guardan localmente en el navegador mediante `localStorage`.

## Publicar con GitHub Pages

GitHub Pages publica automáticamente la rama `main` desde la carpeta raíz. La portada redirige al juego en `PONG.html`. Sitio publicado: [fabry01000011.github.io/PONGLEX](https://fabry01000011.github.io/PONGLEX/).