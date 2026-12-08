# ViceWave Studio — Sitio Web Multipágina

Sitio web responsivo de demostración para **ViceWave Studio**, un estudio ficticio de diseño y desarrollo digital enfocado en negocios costeros (restaurantes, clubes de playa, hoteles boutique y festivales). Construido con HTML5 semántico, CSS3 con variables de tema automático (diurno/oscuro) y Tailwind CSS v4 vía Play CDN, sin JavaScript propio.

## Enlace al proyecto publicado

* **Sitio en vivo (GitHub Pages):** https://catherineusme.github.io/vicewave-studio-isabel-usme/
* **Repositorio:** https://github.com/CatherineUsme/vicewave-studio-isabel-usme

---

## Páginas incluidas

* **`index.html` (Inicio):** Portada con propuesta de valor, resumen de los cuatro servicios principales, narrativa *De la calle a la pantalla* con métricas de demostración, portafolio de tres proyectos ficticios (*Ocean Club*, *Bahía Bistro* y *Coast Fest*), testimonios de ejemplo y llamado a la acción hacia contacto.
* **`servicios.html` (Servicios):** Portada de servicios, catálogo detallado con alcance, dos beneficios y caso de uso por cada servicio, proceso de trabajo en cuatro etapas (`01` a `04`) y enlace directo al formulario.
* **`contacto.html` (Contacto):** Portada, canales directos de contacto ficticios, formulario con validación nativa HTML5 (`required`, `minlength`, `type="email"` y mensajes de ayuda asociados con `aria-describedby`) y sección de preguntas frecuentes.

---

## Decisiones técnicas y sistema visual

* **Tailwind CSS v4 (Play CDN) + CSS propio (`css/site.css`):** Se cargó el Play CDN en el `<head>` antes de `css/site.css` para que las reglas propias mantengan prioridad en la cascada sin procesos de compilación local.
* **Temas diurno y oscuro automáticos:** Definición de las 13 variables de color en `:root` y su reasignación automática dentro de `@media (prefers-color-scheme: dark)`.
* **Tipografía:** `Barlow Condensed` (pesos 700 y 800) para encabezados, `Georgia` en cursiva con color de acento para fragmentos destacados y tipografía del sistema (`system-ui`) a `16px` para lectura y controles.
* **Accesibilidad sin JavaScript propio:** Navegación desplegable móvil implementada con `<details>` y `<summary>`, estados `:focus-visible` y `:user-invalid` diferenciados, área táctil mínima de `44px` en controles interactivos, `aria-current="page"` en el enlace activo e íconos decorativos marcados con `aria-hidden="true"`.

---

## Problema resuelto: Menú móvil sin JavaScript propio y desbordamiento horizontal

* **Problema inicial:** Al implementar la navegación móvil desplegable con las etiquetas `<details>` y `<summary>` (para cumplir con la restricción de no escribir scripts propios ni manejadores `onclick`), reutilicé la misma estructura de lista (`<ul>`) del menú de escritorio con las clases `flex gap-12`. Al abrir el menú en pantallas estrechas (320 px y 375 px), los enlaces se alineaban en fila horizontal en lugar de apilarse, provocando desbordamiento fuera de la pantalla y superposición con el contenido inferior.
* **Solución aplicada:** Cambié la dirección del contenedor flexible interno del menú desplegable a columna (`flex-col`), ajusté el espaciado entre elementos (`gap-1`) y asigné un fondo sólido con la variable de superficie (`var(--surface)`), altura táctil mínima de `44px` en cada enlace y `z-index` superior. De este modo, el menú abre y cierra únicamente con teclado (`Tab` + `Enter`/`Espacio`) sin desbordar el ancho de 320 px.
---

## Estructura del proyecto

```text
vicewave-studio-isabel-usme/
├── index.html
├── servicios.html
├── contacto.html
├── README.md
├── PROMPTS.md
├── BITACORA.md
├── css/
│   └── site.css
└── assets/
    ├── HeroCosta.jpeg
    ├── OceanClub.jpeg
    ├── BahiaBistro.jpeg
    └── CoastFest.jpeg
```


