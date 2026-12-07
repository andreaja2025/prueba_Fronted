# Altura Cowork · Landing page

Simulacro de prueba técnica frontend (Coder Junior). Es una sola página (`index.html`) hecha con HTML semántico y CSS propio. Es mobile-first y no usa JavaScript.

## Cómo verla

Abre `index.html` en el navegador. No hace falta instalar nada; la fuente Poppins se carga desde Google Fonts.

## Estructura

```
index.html
css/
  styles.css        estilos ordenados por secciones con comentarios
assets/
  img/
    coworking.svg   ilustración de la sección Nosotros
  icons/            (los íconos van dentro del HTML como SVG)
```

## Secciones

| Sección | id |
|---|---|
| Encabezado | `#home` |
| Hero | `#hero` |
| Nosotros | `#about` |
| Espacios | `#spaces` |
| Preguntas frecuentes y boletín | `#faq` |
| Opiniones | `#testimonials` |
| Precios (plus) | `#pricing` |

## Decisiones técnicas

**¿Por qué esa etiqueta y no un `<div>`?**
- `<header>`, `<nav>`, `<main>`, `<section>` y `<footer>` son los landmarks, y un lector de pantalla puede saltar entre ellos.
- Las preguntas usan `<details>` y `<summary>`, que se abren y cierran solos y funcionan con teclado.
- Cada opinión es un `<article>` con `<figure>`: la cita va en `<blockquote>` y el autor en `<figcaption>`.
- Los espacios y los precios son listas (`<ul>`) porque son grupos de elementos del mismo tipo.
- Solo quedan `<div>` donde hacen falta para el layout, como el contenedor y las columnas del grid.

**¿Cómo se resolvió el menú sin JavaScript?**
El menú es un `<input type="checkbox">` oculto con `.visually-hidden` y un `<label>` que lo activa. Cuando el checkbox está marcado, `.nav-toggle-input:checked ~ .nav-list` muestra la lista. Como el checkbox sigue siendo enfocable, el menú también se abre con el teclado: Tab y luego espacio. Desde 768px el botón se oculta y la lista queda en línea.

**¿Y el carrusel?**
En móvil, `.carousel-track` es un flex con `overflow-x: auto` y `scroll-snap-type: x mandatory`, así que cada tarjeta se ajusta al deslizar. Los indicadores 1, 2 y 3 son enlaces a `#testimonial-1`, `#testimonial-2` y `#testimonial-3`; el navegador desplaza el carrusel hasta esa tarjeta. Desde 1024px el carrusel pasa a ser un grid de 3 columnas y los indicadores se ocultan.

**Otros detalles**
- Todos los tokens del sistema de diseño están en `:root`.
- El header es `sticky`. Por eso las secciones tienen `scroll-margin-top`, y el `html` usa `scroll-behavior: smooth`.
- La decoración del hero se hace solo con CSS: `radial-gradient` para el resplandor y `repeating-linear-gradient` para las líneas diagonales.
- El error del correo se muestra con `:user-invalid`. Si el navegador no lo soporta, se usa `:invalid:not(:placeholder-shown)` dentro de `@supports`.
- Hay estados `:hover`, `:focus-visible` y `:active` con `transition`. En el plan destacado el foco es oscuro para que se vea sobre el ámbar.
- Los títulos usan `clamp()`, los textos `rem` y los layouts `%` y `fr`.
- Las media queries son `min-width` en 768px y 1024px.
- No se usan `!important`, estilos en línea ni selectores por id para estilizar.
