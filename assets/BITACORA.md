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


---
  ## [01:55 – 02:35] Etapa 4: Maquetación completa de la página de Servicios (`servicios.html`)
- **Qué hice:**
  1. Actualicé el `<title>`, la descripción y pasé el atributo `aria-current="page"` únicamente a los enlaces de **Servicios** (escritorio, móvil y pie de página).
  2. Armé la portada con el degradado radial de marca y el título partido en dos líneas usando `block` en el fragmento destacado (*«De la identidad a la reserva»*).
  3. Construí el catálogo de los cuatro servicios (*Branding e identidad*, *Experiencias web*, *Sistemas de reservas* y *Campañas y crecimiento*) en una cuadrícula de 1 columna en móvil y 2 en escritorio, ampliando cada tarjeta con su alcance, dos beneficios en lista, un caso de uso e íconos SVG decorativos marcados con `aria-hidden="true"`.
  4. Agregué la sección **Cómo trabajamos** sobre el fondo alterno (`--tint`) usando una lista ordenada (`<ol>`) con los 4 pasos cronológicos (`01` al `04`), línea superior de acento, números en `Georgia` cursiva y la sección final con el botón píldora *Abrir el formulario* apuntando a `contacto.html#formulario`.
- **Qué problemas me encontré y cómo los resolví:**
  - *Bloqueo en el editor Vim durante la fusión de ramas:* Al traer los cambios de `develop` a `feature/services`, Git abrió Vim esperando un mensaje de confirmación y, al estar en modo inserción, `:wq` se escribía dentro del texto en lugar de cerrar el editor. Lo resolví saliendo del editor, ejecutando `git merge --abort` para limpiar la fusión pendiente y repitiendo el comando con `-m` para pasar el mensaje directamente sin abrir Vim.
  - *Degradado de portada poco visible y errores de semántica al revisar el HTML:* Ajusté `.portada-hero` en `css/site.css` combinando un `radial-gradient` con `color-mix()` para lograr el brillo superior derecho en ambos temas. Además, al revisar el código corregí un doble `<h1>` en el subtítulo de catálogo (pasándolo a `<h2>`) y saqué las listas `<ul>` de beneficios que habían quedado metidas dentro de etiquetas `<p>`.
- **Evidencia:**
  - Commit `feat(services): maqueta portada, catalogo de servicios y proceso en servicios.html` en `feature/services`.
  - Pull Request #3 (`feature/services` -> `develop`).
  - Pruebas responsivas en 320 px, 768 px y 1440 px en tema claro y oscuro, verificando que los íconos decorativos queden ocultos a lectores de pantalla y que el enlace final navegue directo al formulario de contacto.

---
## [02:35 – 03:15] Etapa 5: Maquetación y validación nativa de Contacto (`contacto.html`)
- **Qué hice:**
  1. Actualicé el `<title>`, la meta descripción y moví el atributo `aria-current="page"` únicamente a los enlaces de **Contacto** (menú de escritorio, menú móvil y pie de página).
  2. Armé la portada de contacto con el degradado radial de marca y el titular dividido en dos líneas (*«Hablemos de tu proyecto»*).
  3. Construí la sección principal (`#formulario`) en dos columnas: a la izquierda los datos de contacto ficticios (correo, teléfono, ubicación y horario) estructurados con lista de definición (`<dl>`) y líneas divisorias, y a la derecha la tarjeta del formulario con los cinco campos obligatorios (`nombre`, `correo`, `negocio`, `servicio` y `mensaje`) usando validación nativa HTML5 (`required`, `minlength`, `type="email"` y `aria-describedby` para los textos de ayuda), sin JavaScript propio.
  4. Cerré la página con la franja de **Preguntas frecuentes** sobre el fondo alterno (`--tint`) presentando los tres bloques informativos en cuadrícula adaptable.
- **Qué problemas me encontré y cómo los resolví:**
  - *Color de relleno oscuro en los campos del formulario:* Al aplicar `background-color: var(--control)` a `input`, `select` y `textarea`, los campos quedaban pintados con el tono malva oscuro destinado a los bordes. Revisé la tabla de variables del diseño, mantuve `--control` exclusivamente para `border-color` y asigné `background-color: var(--bg)` al fondo de los campos para conservar el contraste limpio tanto en tema claro como en oscuro.
  - *Ajustes de estructura y validación en los selectores:* Al revisar el HTML detecté que faltaba separar cada pareja `<label>` + `<input>`/`<select>` en su propio contenedor `<div>` dentro del Grid de dos columnas y que las opciones válidas de los `<select>` tenían `value=""` vacío (lo que bloqueaba la validación de `required`). Envolví cada campo en su contenedor y asigné valores reales a cada `<option>`.
- **Evidencia:**
  - Commit `feat(contact): maqueta portada, formulario con validacion nativa y preguntas frecuentes en contacto.html` en `feature/contact`.
  - Pull Request #4 (`feature/contact` -> `develop`) y Pull Request final (`develop` -> `main`).
  - Pruebas de validación nativa pulsando *Comprobar formulario* con campos vacíos, formatos de correo incorrectos y envío válido en modo claro y oscuro a 320 px, 768 px y 1440 px.

## [03:15 – 03:35] Etapa 6: Documentación (`README.md`, `PROMPTS.md`) y publicación en GitHub Pages
- **Qué hice:** Redacté la documentación completa del proyecto en `README.md` y el registro del uso de IA en `PROMPTS.md`, verifiqué las rutas relativas y la responsividad de las tres páginas en modo claro y oscuro, integré `develop` en `main` mediante Pull Request y activé GitHub Pages.
- **Qué problemas me encontré y cómo los resolví:**
Un link de ver hablemos de tu proyecto roto.
- **Evidencia:** Commit `docs: completa README, PROMPTS y cierre de bitacora`, Pull Request final (`develop` -> `main`) y sitio publicado en vivo[cite: 14, 16, 18].