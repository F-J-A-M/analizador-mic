# Analizador de placas MIC

Herramienta web para analizar placas de 96 pocillos de microdilución en caldo.
Se pegan las absorbancias del lector de placas y devuelve el porcentaje de
inhibición de cada pocillo, la concentración mínima inhibitoria (CMI) y la CI50.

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
- Calcula el factor Z' de la placa como control de calidad.
- Dibuja un mapa de calor de la placa y las curvas dosis-respuesta.
- Copia los resultados al portapapeles en formato de tabla.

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

## Estructura

Un único archivo, `index.html`, con el HTML, los estilos y el código dentro. No
hay dependencias, ni instalación, ni paso de compilación: editar ese archivo y
guardarlo es todo lo que hace falta para cambiar la herramienta.
