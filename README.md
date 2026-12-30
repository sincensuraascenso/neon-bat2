# 🦇 Neon Bat — ASC Creative Coding 001

Arte generativo de **Ascenso Sin Censura** · Versión 2.0

Un murciélago de neón dibujado y animado mediante código. Sus alas se deforman, el cuerpo flota y un sistema de partículas orbita a su alrededor. No hay GIF, vídeo ni imagen de un murciélago detrás de la animación: JavaScript redibuja cada fotograma en un lienzo HTML.

![Vista previa del proyecto Neon Bat](preview.png)

## ✨ Características

- Lienzo vertical de 1080 × 1920 píxeles (9:16).
- Tres paletas: Acid Forest (verde y lila), Lunar (violeta y rosa) y Ember (coral y amarillo).
- Movimiento continuo, estelas, partículas y ondas sinusoidales.
- Escritura progresiva de la función real que calcula la postura.
- Control de velocidad, pausa y reinicio.
- Grabación de 15 segundos en MP4 o WebM, según el navegador.
- No necesita instalar Node.js, Python ni dependencias. Se ejecuta localmente y en GitHub Pages.

## 🚀 Cómo ejecutarlo

1. Descarga los archivos o visita el repositorio y pulsa **Code → Download ZIP**.
2. Descomprime el ZIP en una carpeta.
3. Abre `index.html` con Chrome, Edge u otro navegador moderno.
4. Escoge una paleta y una velocidad. Puedes ocultar el código de la composición.
5. Pulsa **Grabar vídeo · 15 s**. Mantén la pestaña visible y espera a que se inicie la descarga.

La grabación no contiene sonido. Las ondas son matemáticas y no reaccionan al audio. Si quieres música, puedes añadir una pista propia o autorizada al editar el vídeo. Algunos navegadores solo exportan WebM; puedes convertirlo a MP4 con un editor compatible.

## 📂 Archivos

| Archivo | Función |
| --- | --- |
| `index.html` | HTML, CSS y JavaScript: interfaz, animación y grabación. |
| `README.md` | Este documento: guía de uso y explicación técnica. |
| `preview.png` | Fotograma de la animación generada por el propio código. Solo se usa en la documentación. |

Todo el programa está en un único HTML para que aprender, editar y publicar resulte sencillo.

## 🧠 Cómo funciona el código

### 1. HTML, CSS y Canvas

HTML crea los controles y un elemento canvas. CSS organiza el estudio y adapta su tamaño a la pantalla. JavaScript usa Canvas 2D para dibujar sobre el lienzo:

```js
const canvas = document.querySelector('#scene');
const ctx = canvas.getContext('2d', {alpha:false});
const W = 540, H = 960;
```

El lienzo tiene 1080 × 1920 píxeles reales, pero se trabaja con coordenadas de 540 × 960 y se duplica la escala con `ctx.setTransform(2,0,0,2,0,0)` para simplificar el dibujo.

### 2. Aleteo con trigonometría

Esta es la función exacta que aparece en el vídeo:

```js
function pose(t) {
  const phase = t * 5.2;
  const flap = Math.sin(phase);
  const spread = 0.79 + 0.17 * flap;
  const lift = -41 * flap;
  const float = 12 * Math.sin(t * 1.8);
  const tilt = 0.055 * Math.sin(t * 1.3);
  return { spread, lift, float, tilt };
}
```

- `t`: tiempo de animación, en segundos.
- `Math.sin()`: genera una oscilación suave entre −1 y 1.
- `phase`: avanza 5,2 radianes por segundo a velocidad normal, aproximadamente 0,83 ciclos por segundo.
- `spread`: abre y cierra las alas horizontalmente entre 0,62 y 0,96.
- `lift`: deforma la altura de sus extremos hasta ±41 unidades de dibujo.
- `float`: hace flotar al cuerpo unos 12 puntos hacia arriba y hacia abajo.
- `tilt`: añade una rotación ligera de hasta 0,055 radianes.

### 3. Cómo se dibujan las alas

`wing(side,p,c,trail)` construye la membrana con un objeto `Path2D` y curvas Bézier y cuadráticas. Las curvas permiten definir un contorno flexible con pocos puntos.

```js
const shape = new Path2D();
shape.moveTo(12, -5);
shape.bezierCurveTo(
  62, -65 + p.lift * .2,
  119, -114 + p.lift * .65,
  239, -111 + p.lift
);
```

Los valores de `p.lift` modifican los puntos durante cada fotograma. `ctx.scale(side*p.spread,1)` refleja la geometría para formar el ala izquierda y la derecha. Las líneas internas representan los huesos alares y los gradientes rellenan las membranas.

### 4. Brillo, estelas y partículas

`bat()` dibuja el cuerpo y ambas alas, aplica gradientes y usa `shadowBlur` para crear el resplandor. Para simular una estela de movimiento, dibuja tres posturas anteriores con baja opacidad.

`particles()` calcula las posiciones de 260 puntos en órbita. Cada partícula combina un ángulo, un radio, una velocidad y una fase diferente:

```js
const a = m.angle + t * m.speed * (m.depth > .5 ? 1 : -1);
const r = m.radius + 8 * Math.sin(t * .8 + m.phase);
const x = cx + Math.cos(a) * r;
const y = cy + Math.sin(a) * r * .69;
```

Seno y coseno convierten coordenadas polares en posiciones cartesianas. El factor 0,69 aplana la órbita en el eje vertical. `random(77)` crea la distribución inicial pseudoaleatoria de forma reproducible.

### 5. Cómo se anima continuamente

`tick(now)` recibe el reloj del navegador, acumula el tiempo transcurrido y llama a `draw(elapsed)`. `requestAnimationFrame(tick)` programa el siguiente fotograma.

La posición se calcula a partir del tiempo, no contando fotogramas. El programa limita cada avance a 100 ms para evitar saltos muy grandes si la pestaña se ralentiza. El rendimiento real depende del dispositivo.

### 6. Escritura del código

El texto no es una simulación inventada:

```js
const sourceLines = pose.toString().split('\n');
```

`drawCode()` revela progresivamente los caracteres de esa función, añade números de línea y colorea palabras reservadas. El resto del programa puede leerse en el archivo HTML.

### 7. Cómo se graba el vídeo

`canvas.captureStream(30)` captura el lienzo con un objetivo de 30 fotogramas por segundo. `MediaRecorder` elige un formato compatible y reúne los fragmentos. Al pasar 15 segundos, se detiene la grabación, se crea un Blob y se genera una descarga local.

No se envía la animación a ningún servidor. El formato y la velocidad de fotogramas efectiva dependen de las capacidades del navegador. La grabación excluye los controles de la interfaz.

## 🎨 Experimenta con el código

| Quiero cambiar… | Busca… |
| --- | --- |
| Colores | `palettes` |
| Rapidez de las alas | `t * 5.2` en `pose()` |
| Amplitud del aleteo | `0.17 * flap` y `-41 * flap` |
| Flotación del cuerpo | `12 * Math.sin(t * 1.8)` |
| Número de partículas | `length:260` |
| Duración de la grabación | `15000` (milisegundos), y actualiza también el texto del botón y del estado |

Guarda los cambios en el HTML y actualiza la pestaña del navegador.

## 🌐 Publicarlo en GitHub Pages

1. Entra en [github.com/new](https://github.com/new).
2. Crea un repositorio público llamado `neon-bat`. No inicialices un README porque ya tienes este.
3. En el repositorio nuevo, pulsa **uploading an existing file**. Si ya tiene archivos: **Add file → Upload files**.
4. Sube `index.html`, `README.md`, `preview.png` sueltos, no el ZIP ni la carpeta que los contiene.
5. Confirma los cambios con **Commit changes**.
6. Ve a **Settings → Pages**.
7. En **Build and deployment → Source**, selecciona **Deploy from a branch**.
8. En Branch selecciona `main` y `/(root)`; pulsa **Save**.
9. Espera al despliegue. En la misma página de Settings aparecerá la URL pública. Si el repositorio se llama neon-bat y tu usuario es TU-USUARIO, normalmente será `https://TU-USUARIO.github.io/neon-bat/`.

[Documentación oficial de GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## 🎬 De código a Reel

Graba la composición vertical desde el estudio, impórtala en tu editor de vídeo y añade narración, subtítulos o música propia/autorizada. Exporta en MP4 1080 × 1920 para compartirla. En la publicación puedes enlazar el repositorio para que otras personas experimenten con el código.

---

**Ascenso Sin Censura** · Arte, programación y curiosidad.
