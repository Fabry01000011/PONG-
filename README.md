# Pong 👍

Juego de Pong ligero para navegador, construido con HTML, CSS y JavaScript vanilla. No necesita dependencias ni proceso de build.

## Ejecutar

Abre `PONG.html` directamente en un navegador moderno. También puedes alojarlo como sitio estático.

## Controles

- Jugador 1: `W` / `S`.
- Jugador 2: `↑` / `↓` o `I` / `K`.
- Pausa: `Space`.
- Reinicio: pulsa `R` y vuelve a pulsar `R` para confirmar; `Esc` cancela.
- Pantalla completa: `F` o el botón de fullscreen en Settings.
- Móvil: arrastra tu lado de la cancha para mover la paleta. En orientación vertical, la cancha se gira para ocupar la pantalla.

## Modos

- **1 Player**: juega contra la CPU; selecciona dificultad Easy, Medium o Hard.
- **2 Players**: dos jugadores en el mismo dispositivo.
- **Two Hands**: una persona controla ambas paletas; la ronda termina cuando la pelota se escapa y el contador registra los golpes consecutivos.

Las partidas son al mejor de 5 o al mejor de 7 juegos. Cada juego se disputa a 5 puntos.

## Ajustes y power-ups

En Settings puedes cambiar el modo, el formato de partida, la dificultad, la velocidad y el tamaño de la pelota.

En Settings también puedes reproducir la playlist integrada de YouTube Music. Para evitar configurar la captura en cada visita, activa **Auto-start microphone** y concede permiso al micrófono; el sonido debe salir por los altavoces (no se detecta con auriculares). La captura directa de audio de pestaña sigue requiriendo compartirla manualmente en cada visita por las restricciones del navegador.

Cada punto concedido añade un segmento a la carga del jugador, hasta seis. Cada power-up consume dos segmentos:

- **SLOW** dura 10 segundos y reduce la velocidad solo mientras el balón se acerca a la paleta afectada; tras el rebote vuelve a la velocidad normal.
- P1: `Z` / `1` BIG, `X` / `2` SLOW, `C` / `3` MINI.
- P2: `7` BIG, `8` SLOW, `9` MINI.
- Two Hands: `Z` / `1` BIG y `X` / `2` SLOW afectan a ambas paletas; cada cuatro golpes añade un segmento.

Los récords se guardan localmente en el navegador mediante `localStorage`.

## Publicar con GitHub Pages

GitHub Pages publica automáticamente la rama `main` desde la carpeta raíz. La portada redirige al juego en `PONG.html`.

https://fabry01000011.github.io/PONG-/