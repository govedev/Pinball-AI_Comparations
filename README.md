# Test de mondelos fronteras

Máquina de pinball jugable en un pueblo alpino nevado de noche. Cada versión es un único archivo HTML con CSS y JS incluidos, sin librerías ni recursos externos.

## Archivos

- `Opus_5.6-pinball.html`: versión generada con Opus 5.6 (controles ← → y Espacio, tres bolas, récord guardado).
- `Astra_6.3-alpine.html`: versión generada con Astra 6.3 (incluye pausa con P y reinicio con R).
- `PROMPT.md`: el enunciado original del juego.
- `Opus_5.6-output.md` y `Astra_6.3-output.md`: resumen que dejó cada modelo sobre su versión.

## Cómo jugar

Abre cualquiera de los `.html` con doble clic en un navegador moderno (necesita WebGL 2 en la versión de Opus).

- **← →**: mover las palas.
- **Espacio**: mantener para cargar y soltar para lanzar la bola.
- **↑ ↓** o el slider: cambiar la velocidad del tiempo (0,1× a 3×).
- **M**: silenciar el sonido.
- Ratón y táctil también funcionan.

## Características

- Física con gravedad y rebotes; las palas transmiten impulso según su velocidad.
- Nieve que cae, se acumula y se abre con la bola.
- 150 pájaros que se posan en los tejados y huyen al acercarse la bola.
- Bumpers que se iluminan al impacto.
- Objetivo: encender las dos casas y la iglesia para subir el multiplicador.
