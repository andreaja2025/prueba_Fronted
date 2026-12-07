# Altura Cowork

Landing page de Altura Cowork para el simulacro de la prueba técnica frontend de Riwi.

La hice con HTML y CSS, sin Bootstrap ni Tailwind y sin JavaScript. Para verla solo hay que abrir `index.html` en el navegador.

## Carpetas

```
index.html
css/styles.css
assets/img/coworking.png
assets/icons/   (menu, monitor, key y users en .png)
```

Los íconos los descargué de Lucide y la imagen de "Nosotros" la saqué del diseño de referencia.

En `styles.css` primero están las variables y el reset, después cada sección en el mismo orden de la página, y al final las media queries para tablet (768px) y escritorio (1024px).

## Cómo hice algunas cosas

### Etiquetas

Usé `header`, `nav`, `main`, `section` y `footer` en vez de puros div, porque así el lector de pantalla entiende las partes de la página.

- Las preguntas frecuentes están con `details` y `summary`, que abren y cierran sin JavaScript.
- Cada opinión es un `article`, y la cita va en un `blockquote`.
- Los espacios y los planes los hice como listas (`ul`).

### Menú del celular sin JavaScript

Hay un checkbox escondido y un `label` que hace de botón "Menú". Cuando le das clic al label se marca el checkbox, y con CSS muestro la lista:

```css
.nav-toggle-input:checked ~ .nav-list {
  display: flex;
}
```

Desde 768px el botón se esconde y el menú queda en una fila.

### Carrusel de opiniones sin JavaScript

En el celular las tarjetas están en fila con `overflow-x: auto`, entonces se pueden deslizar, y `scroll-snap` las deja bien ubicadas. Los botones 1, 2 y 3 son enlaces a `#testimonial-1`, `#testimonial-2` y `#testimonial-3`. En escritorio se ven las tres tarjetas, así que escondo los botones.

### Pasarla por validator.w3.org.
Primera prueba: 
![Captura de pantalla](./assets/Screenshot%20From%202026-12-07.png)

Correción de errores:
![Captura de pantalla](./assets/Screenshot%20From%202026-12-073.png)
### Otras cosas

- Los colores están como variables en `:root`.
- El fondo del hero es solo CSS, con `radial-gradient` y `repeating-linear-gradient`.
- El error del correo se muestra con `:user-invalid`.
- Los títulos usan `clamp()` para cambiar de tamaño según la pantalla.
- No usé `!important`, ni estilos en línea, ni selectores con id.


