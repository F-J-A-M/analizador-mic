# Analizador de placas MIC

Herramienta web para analizar placas de 96 pocillos de microdilución en caldo.
Se pegan las absorbancias del lector de placas y devuelve el porcentaje de
inhibición de cada pocillo, la concentración mínima inhibitoria (CMI) y la CI50.

Forma parte de [Handlens](https://f-j-a-m.github.io/es/), una colección gratuita de herramientas web para investigar.

## Qué hace

- Lee la placa pegada tal cual sale del lector (tabuladores, punto y coma o
  espacios; decimales con coma o con punto; etiquetas de fila A–H opcionales).
- Agrupa como réplicas las filas a las que se da el mismo nombre de muestra, y
  calcula la media y la desviación estándar entre ellas.
- Calcula el % de inhibición de cada pocillo frente a los controles de
  crecimiento y de esterilidad.
- Da la CMI al umbral elegido (90 % por defecto), tanto de la media como de cada
  réplica por separado.
- Estima la CI50 por interpolación lineal en log2 de la concentración.
- Ajusta un modelo logístico de 4 parámetros a cada curva y da la CI50 con su
  intervalo de confianza del 95 %, la pendiente de Hill y el R².
- Compara muestras entre sí: ANOVA de Welch y pruebas t de Welch por pares con
  corrección de Holm, con el tamaño del efecto y su intervalo de confianza.
- Compara CI50 entre muestras como razón de potencia con intervalo de confianza.
- Control de calidad: factor Z', CV entre réplicas, concordancia esencial de la
  CMI (±1 dilución) y avisos cuando la CMI o la CI50 caen fuera del rango
  ensayado.
- Dibuja un mapa de calor de la placa y las curvas dosis-respuesta ajustadas.
- Copia los resultados al portapapeles en formato de tabla.

La sección estadística distingue entre réplicas técnicas y biológicas, y avisa
de forma explícita de que los contrastes sobre réplicas técnicas describen la
placa y no sirven como prueba de una diferencia biológica.

Admite que las diluciones avancen por columnas (1 → 12) o por filas (A → H), y
que los controles estén en las posiciones que se indiquen.

## Cómo se usa

Abre `index.html`. Funciona de dos maneras:

- **Publicado en la web**, a través de GitHub Pages.
- **En local**, descargando `index.html` y abriéndolo con doble clic. No
  necesita conexión ni instalar nada. Sin internet, las tipografías se
  sustituyen por las del sistema; todo lo demás funciona igual.

La página se abre con datos de ejemplo cargados, marcados como tales, para ver
cómo funciona antes de pegar los propios.

## Privacidad de los datos

Los datos que se pegan **no salen del navegador de quien los pega**. No se
envían a ningún servidor. La configuración (concentraciones, umbral, nombres de
muestra) se guarda en el almacenamiento local del navegador para no tener que
repetirla, y se puede borrar vaciando los datos del sitio.

Esto implica que la herramienta **no sirve como registro compartido**: cada
persona ve solo sus propias placas.

## Fórmulas

Con `blanco` = media de los pocillos de control de esterilidad y
`crecimiento` = media de los controles de crecimiento menos el blanco:

```
% inhibición = 100 × (1 − (A_pocillo − blanco) / (crecimiento − blanco))
```

- **CMI**: la concentración más baja que alcanza el umbral y en la que todas las
  concentraciones superiores también lo alcanzan. Si la concentración más alta
  no llega al umbral, se informa como «>» esa concentración.
- **CI50**: interpolación lineal en log2 de la concentración entre los dos
  puntos que cruzan el 50 % de inhibición.
- **Z'**: `1 − 3(σ_crecimiento + σ_esterilidad) / |µ_crecimiento − µ_esterilidad|`.
  Por encima de 0,5 la placa se considera robusta.
- **Ajuste logístico de 4 parámetros**:
  `y = B + (T − B) / (1 + 10^(h·(log₁₀CI50 − log₁₀c)))`, por mínimos cuadrados
  con Nelder-Mead. Con asíntotas libres, la CI50 que se informa es la
  concentración a la que la curva cruza el 50 % de inhibición, que solo coincide
  con el punto de inflexión si B = 0 y T = 100.
- **Contrastes**: t de Welch y ANOVA de Welch (no asumen varianzas iguales), con
  corrección de Holm para comparaciones múltiples.
- **Comparación de CI50**: se ajusta una curva por réplica y se comparan los
  log₁₀(CI50); el promedio que se informa es la media geométrica.

### Verificación

Las funciones estadísticas están comprobadas contra valores de referencia:
cuantiles tabulados de las distribuciones t y F, un cálculo a mano de la t de
Welch con sus grados de libertad de Welch-Satterthwaite, la identidad F = t²
entre el ANOVA de Welch y la t de Welch con dos grupos, la monotonía de la
corrección de Holm, y la recuperación de los parámetros de una curva logística
simulada sin ruido.

## Estructura

La herramienta es un único archivo, `index.html`, con el HTML, los estilos y el código dentro. No
hay dependencias, ni instalación, ni paso de compilación: editar ese archivo y
guardarlo es todo lo que hace falta para cambiar la herramienta.

## Versión en inglés

`en/index.html` es la misma herramienta en inglés, servida en
<https://f-j-a-m.github.io/analizador-mic/en/>. No se escribe a mano: la **genera un
programa** a partir de la española, para que el código de cálculo sea
exactamente el mismo en los dos idiomas.

- `traduccion/ingles.txt` es la tabla de traducción: dice de qué archivo sale, a
  cuál va y, línea a línea, qué texto español (`-`) se cambia por qué texto
  inglés (`+`). Con `~` se marca lo que debe quedarse en español. Los textos
  `L('español','inglés')` ya van en los dos idiomas y no se tocan.
- `python3 traduccion/generar.py` rehace la página en inglés; `--revisar` solo
  comprueba que está al día y falla si no lo está.

**Después de tocar `index.html` hay que volver a generar la versión en inglés.**
Si un texto de la tabla ya no está en la página, el programa se para y dice
cuál: entonces hay que actualizar la tabla, nunca el archivo generado.

## Cómo citar

Álvarez-Martínez FJ. Analizador de placas MIC [aplicación web]. 2026. <https://doi.org/10.5281/zenodo.25572525>

La página ofrece la cita en texto, BibTeX y RIS. Sale de los datos que hay al
final de `index.html`, donde está el DOI de Zenodo en `DOI`. Ese DOI vale para
todas las versiones; cada versión publicada tiene además el suyo. El depósito
lleva el título en los dos idiomas (MIC Plate Analyzer / Analizador de placas MIC), porque la
página inglesa cita la herramienta con su nombre en inglés.

`tarjeta.png` es la imagen que aparece al compartir el enlace; la de la página
inglesa está en `en/tarjeta.png`.

## Créditos

Herramienta programada por Francisco Javier Álvarez-Martínez, que responde del
contenido, con ayuda de Claude, un modelo de inteligencia artificial de Anthropic.

## Licencia

[MIT](LICENSE).
