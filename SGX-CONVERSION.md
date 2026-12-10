# Flappy Bus - SGX.Spark

## Qué hace esta app

"Flappy Bus" es un Flappy Bird en Three.js protagonizado por una guagua 3D (modelo GLB): tap, clic o Espacio para dar el impulso, esquivando columnas de obstáculos que se acercan. Incluye un sistema "Timewarp" que acelera el entorno con el tiempo y un motor de audio nativo por WebAudio (conga al volar, palmada al puntuar, crash al caer) sin archivos de sonido.

Sus funciones principales, según su código:

- Panel de desarrollador dat.gui integrado con 4 carpetas: estética (URL de textura para los obstáculos y escala/rotación del modelo), físicas (gravedad y fuerza del tap), dificultad (velocidad, apertura y frecuencia) y Timewarp (intervalo e incremento), todo ajustable en vivo.
- Sistema de exportación: genera un HTML de producción autónomo con los valores exactos configurados (sin dat.gui) y lo muestra en un modal para copiarlo y pegarlo en Wix o un embed.
- Detección de colisiones por cajas (Box3), sacudida de cámara y destello de daño al morir, y pantalla de fin con el total de obstáculos superados.

## Conversión SGX (qué se le hizo)

Conversión aplicada el 9 de diciembre de 2026, commit `6a87ee49`.

- **CSS oficial del MCP incluido:** bloque con el CSS exacto del SGX Design System (tokens `:root` y componentes `.sgx-*`) en el head, antes del CSS propio de la app, con la importación oficial de fuentes (Orbitron, Chakra Petch, Exo 2, Share Tech Mono). Sin bloques `@theme` de Tailwind v4 (esta app no usa Tailwind).
- **Escena base al sistema:** el cielo azul claro `#87CEEB` (fondo del body y niebla de la escena) pasó al navy oficial `#05080F`: el juego ahora vuela sobre el fondo del sistema, con la niebla a juego. La luz direccional pasó de blanco a crema oficial `0xFFF9E2` (la ambiental quedó neutra: ilumina el modelo GLB de la guagua).
- **Alerta oficial:** el rojo `#ff3333` del titular de fin y del botón de cerrar pasó a `#FFBB00` (con su texto a negro base), y el destello de daño de `red` a `#FFBB00`.
- **Panel de fin oficializado:** fondo a `rgba(5,5,5,0.9)`, texto a crema, radio de 10px eliminado y corte de 45 grados de 15px; conserva su borde amarillo oficial de 3px.
- **Fuentes fuera de sistema eliminadas:** Courier New salió de toda la app: el cuerpo y el área de código usan `var(--font-mono)` (Share Tech Mono), el botón de acción `var(--font-hud)` y el título `var(--font-display)`. El área de código del exportador pasó de fondo `#111` con texto verde terminal `#0f0` a metal oscuro oficial con cian de telemetría `#00DDFF`.
- **Encabezado HUD del MCP integrado** en el `#ui` propio, sobre el título: índice `03` en mono, LED oficial con el color del pilar Spark (#B87000) y `SGX.Spark // Flappy Bus` en Chakra Petch.
- **El código que la app exporta también migró:** el template de producción que genera el botón de exportar trae los mismos valores nuevos (fondo navy, niebla navy, luz crema, alerta, panel con corte y fuentes Share Tech Mono/Orbitron por nombre, porque ese archivo es autónomo y no carga los tokens).
- **Identidad:** título `SGX.Spark // Flappy Bus`, favicon oficial `sgx-gear.svg` y theme-color #050505.
- Sistema: SGX Design System v2026.10 (MCP de Spatialgineers). La lógica del juego, su física y el exportador no se modificaron (ver los únicos cambios de JavaScript, abajo).

## Cambios en JavaScript (solo valores visuales)

| Línea | Antes | Después |
|---|---|---|
| Niebla de la escena (app y template exportado) | `0x87CEEB` | `0x05080F` (navy oficial) |
| Luz direccional (app y template exportado) | `0xffffff` | `0xFFF9E2` (crema oficial) |
| CSS embebido del template exportado: fondo, textos, panel de fin, destello y fuentes | `#87CEEB`, `white`, panel redondeado, `red`, Courier New | `#05080F`, `#FFF9E2`, panel con corte de 45°, `#FFBB00`, Share Tech Mono / Orbitron |

El resto del script quedó byte a byte idéntico al original (física del vuelo, Timewarp, audio, dat.gui y la lógica del exportador intactos), verificado con diff del bloque script y `node --check`.

## Qué quedó sin migrar

- El panel dat.gui es una librería de desarrollo de terceros con sus propios estilos inyectados: no se recoloreó (es la herramienta de ajuste del sandbox, no la cara del juego).
- Los obstáculos conservan su material blanco translúcido o la textura que el usuario cargue por URL: es configuración del sandbox, no chrome fijo.
- La luz ambiental se quedó en blanco neutro a propósito (ilumina el GLB de la guagua, con materiales propios), el mismo criterio que en sgxmorph y sgxbolines.

## Cómo revertir

El estado previo a la conversión está en el commit anterior de este repo; la conversión es un solo commit.
