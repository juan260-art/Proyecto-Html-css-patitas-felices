
# Fundación Patitas Felices — Maqueta Web (HTML + CSS)
Proyecto entregable: maqueta web estática para la Fundación Patitas Felices. Incluye HTML, CSS nativo, recursos y wireframes.

## Estructura de carpetas
```
patitas_felices_project/
  index.html
  perfil.html
  contacto.html
  css/
    style.css
  js/
    app.js
  images/
    logo.svg, card1.svg, card2.svg, ... (placeholders SVG)
  wireframes/
    wire_desktop.svg, wire_tablet.svg, wire_mobile.svg
  README.md
```

## Descripción del proyecto
Esta maqueta cumple los requisitos solicitados:
- Página de inicio con banner, carrusel automático (CSS-only), secciones de misión/visión y llamados a la acción.
- Galería / mosaico de eventos.
- Catálogo de animales (8 tarjetas) con estados "Disponible" y "Adoptado".
- Perfil de animal estático (`perfil.html`).
- Formulario de contacto con estados de validación simulados mediante clases CSS (`.show-error`, `.show-success`).
- Footer con información de contacto y enlaces a redes sociales.
- Diseño responsive con **3 breakpoints**: desktop, tablet y mobile.
- Interacciones simuladas mediante CSS (carrusel con `@keyframes`, chips/filters visuales, estados de formulario). No se usa JavaScript para interacción real.

## Cómo abrir el proyecto (instrucciones)
1. Abre la carpeta `patitas_felices_project` en tu editor (por ejemplo, Visual Studio Code).
2. Abre `index.html` en tu navegador (clic derecho > Open with Live Server / Open in Browser).
3. Para ver la maqueta responsive, cambia el tamaño de la ventana o usa las herramientas de desarrollo (F12) > Toggle device toolbar.

## Notas técnicas y decisiones
- El carrusel principal está implementado con `@keyframes` para que avance automáticamente cada 3s por slide (total 9s para 3 slides).
- Se deja la carpeta `js/` con `app.js` vacío porque se pide que la maqueta simule interacciones con CSS puro; sin embargo, si en futuro se desea agregar lógica real, la estructura ya está preparada.
- Las imágenes son SVGs de placeholder; puedes sustituirlas por fotografías reales manteniendo los mismos nombres de archivo en la carpeta `images/`.
- Para simular errores/éxitos en el formulario, añade la clase `.show-error` o `.show-success` al elemento `<form class="contact-form">` en `contacto.html`.

## Capturas (visualización local)
Abre `index.html` y `contacto.html` para ver las vistas principales. Los wireframes están en `wireframes/` como SVGs para referencia del docente.

## Repositorio y commits
Para entregar en GitHub, crea un repositorio e importa esta carpeta, luego realiza commits siguiendo Conventional Commits (ejemplo: `feat(ui): add hero section and carousel`).

---
Si quieres, puedo:
- Generar un archivo ZIP descargable con todo el proyecto listo.
- Subir el proyecto a un repositorio GitHub (si me das permiso y credenciales o instrucciones).
- Reemplazar los placeholder SVG por fotos reales que me proporciones.
- Ajustar colores, tipografías o añadir más breakpoints.
