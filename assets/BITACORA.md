# Bitácora de Desarrollo — ViceWave Studio

Aquí voy anotando paso a paso lo que fui construyendo, los problemas que me encontré en el camino y las pruebas que hice durante el simulacro.

---

## [00:00 – 00:20] Etapa 1: Carpeta del proyecto y ramas en Git
- **Qué hice:** Creé el repositorio público `vicewave-studio-isabel-usme` en GitHub junto con los archivos base del proyecto (`index.html`, `servicios.html`, `contacto.html`, `css/site.css`, la carpeta `assets/` y los documentos `README.md`, `PROMPTS.md` y `BITACORA.md`). También dejé listas las 5 ramas: `main`, `develop`, `feature/home`, `feature/services` y `feature/contact`.
- **Qué vi:** Al revisar con `git branch -a`, confirmé que las 5 ramas quedaron creadas tanto en mi computador como en GitHub, dejando `main` quieta para la entrega final y `develop` para ir juntando los avances.
- **Evidencia:** Primer commit `chore: inicializa estructura minima del proyecto` en `main` y ramas creadas en GitHub.

---

## [00:20 – 01:00] Etapa 2: Colores, fuentes y estructura base de las 3 páginas
- **Qué hice:**
  1. En `css/site.css` guardé todos los colores del diseño para el modo claro y configuré el cambio automático a modo oscuro cuando el sistema operativo del usuario lo tiene activado.
  2. Puse las fuentes del proyecto (`Barlow Condensed` para los títulos, `Georgia` en cursiva para las palabras destacadas y la letra normal del sistema a `16px` para los textos), además de crear las clases para las tarjetas, los botones y los efectos al pasar el mouse o navegar con teclado (asegurando que todos los botones midan al menos `44px` de alto para poder tocarlos fácil en celular).
  3. Armé el encabezado y el pie de página. Puse Tailwind antes de mi `site.css` para que mis estilos propios manden, agregué el menú de escritorio marcando la página actual, hice el menú desplegable de celular usando solo HTML (`<details>` y `<summary>`) y puse el aviso de estudio ficticio abajo.
- **Qué problemas me encontré y cómo los resolví:**
- *No sabía hacer el menú desplegable sin JavaScript:* Como el simulacro no deja usar JavaScript propio, no sabía cómo armar el menú móvil ni conocía las etiquetas `<details>` y `<summary>` (ni cómo quitarles la flechita nativa con `display: none`). Investigué cómo funcionaban, las implementé como un botón desplegable y, al probarlo, vi que los enlaces se abrían hacia el lado saliéndose de la pantalla porque tenía `flex` sin `flex-col`; lo arreglé apilándolos en columna con `flex-col` y `gap-1`.
  - *El logo no cambiaba en modo oscuro:* Al poner el logo con una etiqueta `<img>`, las letras se quedaban negras cuando pasaba la página a fondo oscuro. Lo solucioné pegando el código del `<svg>` directamente en el HTML para que las letras tomaran el color del texto de cada tema automáticamente.
  - *Pasar la base a las otras ramas:* Subí el avance de `feature/home` a `develop` con un Pull Request y luego actualicé `feature/services` y `feature/contact` para que las tres páginas tuvieran el mismo encabezado y pie de página (cambiando en cada una el enlace que aparece como página activa).
- **Evidencia:**
  - Commits `feat(home): maquetacion HTML y etiquetas globales css` y `feat(home): completa esqueleto comun y estilos de header y footer`.
  - Pull Request #1 (`feature/home` -> `develop`).
  - Pruebas en el inspector de Chrome cambiando entre tema claro y oscuro, y revisando el menú móvil con teclado (`Tab` y `Enter`) a `320 px` sin que nada se saliera de la pantalla.

---

  ## [01:00 – 01:55] Etapa 3: Maquetación completa de la página de Inicio (`index.html`)
- **Qué hice:**
  1. Armé la portada (`#hero`) usando CSS Grid para que en celular quede en una columna (dejando el texto y los botones antes de la imagen costera) y en escritorio pase a dos columnas lado a lado. Usé Flexbox para acomodar los dos botones en forma de píldora (*Hablemos de tu proyecto* y *Ver proyectos*) y apliqué `Georgia` en cursiva con el color de acento al fragmento destacado del título principal.
  2. Construí la sección **Qué hacemos** (`#servicios`) con CSS Grid adaptable (1 columna en celular, 2 en tablet y 4 en escritorio) para mostrar los cuatro servicios en tarjetas con fondo `--surface` y el enlace *Ver los servicios* alineado a la derecha.
  3. Agregué la franja **De la calle a la pantalla** usando el fondo alterno (`--tint`) y una cuadrícula para las cuatro métricas de demostración (`12`, `8`, `72%` y `2`).
  4. Maqueté la sección **Proyectos y testimonios** (`#proyectos`) con las tres tarjetas del portafolio (*Ocean Club*, *Bahía Bistro* y *Coast Fest*) dejando `alt=""` vacío en sus portadas para no repetir el título con los lectores de pantalla, los testimonios ficticios de Julián y Marina, y el cierre con el enlace hacia contacto.
- **Qué problemas me encontré y cómo los resolví:**
  - *No sabía cómo estructurar semánticamente las citas de los testimonios:* Al principio no tenía claro qué etiquetas usar para mostrar las opiniones de Julián y Marina sin poner simples párrafos sueltos. Revisé las reglas de HTML5 semántico del enunciado y aprendí a combinar `<figure>` como contenedor de cada testimonio, `<blockquote>` para envolver la cita textual y `<figcaption>` para asociar el nombre y el negocio de cada persona ficticia.
  - *Errores de sintaxis al aplicar clases en "Qué hacemos":* Al armar el encabezado de la sección escribí los atributos de Flexbox sin `class="..."` y puse un punto delante de `.superficie` dentro del HTML, lo que impedía que el enlace se alineara a la derecha y que las tarjetas tomaran su fondo. Corregí ambos atributos y verifiqué que las tarjetas quedaran con su borde y color correctos.
- **Evidencia:**
  - Commit `feat(home): maqueta portada hero responsiva, secciones servicios, metricas, proyectos y testimonios` en `feature/home`.
  - Pull Request #2 (`feature/home` -> `develop`).
  - Pruebas visuales en 320 px, 375 px, 768 px y 1440 px en modo claro y oscuro, comprobando el orden de lectura de la portada en celular y el funcionamiento del ancla `#proyectos`.