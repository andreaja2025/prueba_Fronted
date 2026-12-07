# Altura Cowork

Landing page de Altura Cowork, hecha para el simulacro de la prueba técnica frontend de Riwi.

La hice con HTML y CSS propio, sin Bootstrap ni Tailwind y sin nada de JavaScript. Para verla solo hay que abrir `index.html` en el navegador.

## Cómo está organizado

```
index.html
css/styles.css
assets/img/coworking.png
assets/icons/
```

En `styles.css` dejé un índice al principio y cada sección del sitio tiene su bloque de estilos, en el mismo orden en que aparece en la página. Las media queries quedaron todas al final. La imagen de "Nosotros" la saqué del diseño de referencia del PDF.

Los íconos los puse directamente dentro del HTML (son de Lucide), por eso la carpeta `icons` está vacía.

## Cosas que me pueden preguntar

### Por qué no usé div en todo

Usé `header`, `nav`, `main`, `section` y `footer` porque con eso el lector de pantalla entiende cómo está armada la página y la persona puede saltar directo al menú o al contenido. Con divs todo sería igual para el lector.

Las preguntas frecuentes están con `details` y `summary` porque ya abren y cierran solas y funcionan con el teclado.

Cada opinión es un `article`, con la cita dentro de un `blockquote` y el nombre de la persona en el `figcaption`.

Los espacios y los planes son listas `ul` porque son varios elementos iguales.

Los div que quedaron son los que necesité para el layout, por ejemplo el `.container` o las columnas del grid.

### El menú sin JavaScript

Usé un checkbox escondido y un `label` que funciona como el botón de "Menú". Cuando le das clic al label se marca el checkbox, y en el CSS tengo esto:

```css
.nav-toggle-input:checked ~ .nav-list {
  display: flex;
}
```

O sea, si el checkbox está marcado, se muestra la lista. El checkbox lo escondí con `.visually-hidden` y no con `display: none` para que se pueda abrir con Tab y la barra espaciadora. Desde 768px el botón desaparece y el menú queda en una sola fila.

### El carrusel sin JavaScript

En celular las tarjetas están en un flex con `overflow-x: auto`, así que se pueden deslizar de lado, y con `scroll-snap` cada tarjeta queda bien ubicada cuando sueltas el dedo. Los botones 1, 2 y 3 son enlaces normales a `#testimonial-1`, `#testimonial-2` y `#testimonial-3`, y el navegador mueve el carrusel hasta la tarjeta. En escritorio caben las tres, así que lo cambio a un grid de 3 columnas y escondo los botones.

### Otras cosas

- Los colores y medidas del diseño están como variables en `:root`, para cambiarlos en un solo lugar.
- El header es `sticky`, entonces les puse `scroll-margin-top` a las secciones para que el header no tape el título cuando llegas desde el menú.
- El fondo del hero es solo CSS: un `radial-gradient` para la luz y un `repeating-linear-gradient` para las líneas diagonales.
- El error del correo sale con `:user-invalid`, que solo se activa después de que la persona escribió algo. Para navegadores que no lo soportan dejé `:invalid:not(:placeholder-shown)`.
- Los títulos usan `clamp()` para crecer con la pantalla sin necesidad de media queries.
- No usé `!important`, ni estilos en línea, ni selectores por id.

## Lo que falta revisar

- Pasarlo por validator.w3.org.
- Probarlo en 320px para confirmar que no aparece scroll horizontal.
- Recorrer toda la página solo con el teclado.
