# Registro de Uso de IA (`PROMPTS.md`) — ViceWave Studio

Este documento registra las principales consultas realizadas a la inteligencia artificial durante el desarrollo de **ViceWave Studio**, explicando qué se preguntó, qué respuesta técnica se obtuvo y cómo se aplicó y verificó en el código del proyecto.

---

## 1. Arquitectura inicial: orden de carga en `<head>` y flujo de ramas en Git
* **Consulta:** Cómo integrar Tailwind CSS v4 por Play CDN junto con `css/site.css` y qué estrategia de ramas usar para organizar el desarrollo por páginas (`main`, `develop`, `feature/home`, `feature/services`, `feature/contact`).
* **Respuesta y aprendizaje:** El `<script>` del Play CDN de Tailwind debe ubicarse antes del `<link rel="stylesheet" href="css/site.css">` para que los estilos propios mantengan prioridad en la cascada. En Git se definió el flujo con `main` como rama final, `develop` como rama de integración y tres ramas `feature/*` para trabajar cada vista de forma aislada antes de fusionar por *Pull Request*.
* **Aplicación y verificación:** Se configuraron los tres archivos HTML (`index.html`, `servicios.html`, `contacto.html`) en la raíz del proyecto con el orden de carga correcto y se crearon y sincronizaron las cinco ramas en local y en GitHub.

## 2. Separación de responsabilidades entre `css/site.css` y Tailwind CSS
* **Consulta:** Qué reglas y variables deben ir en `css/site.css` frente a las utilidades de Tailwind en el HTML, y cómo evitar repetir clases de color en etiquetas como `<body>`.
* **Respuesta y aprendizaje:** En `css/site.css` se centralizan las 13 variables de color en `:root`, la reasignación automática para modo oscuro mediante `@media (prefers-color-scheme: dark)`, los estilos base de `body` y encabezados (`Barlow Condensed` y `Georgia` en cursiva), clases de función (`.superficie`, `.fondo-alterno`, `.btn-principal`, `.btn-secundario`) y estados de accesibilidad (`:focus-visible`, `:user-invalid`). En el HTML se dejaron las clases de estructura y diseño adaptable (`grid`, `flex`, `gap-*`, `md:*`, `lg:*`).
* **Aplicación y verificación:** Se limpiaron clases innecesarias en `<body>` y se comprobó en las DevTools del navegador que al alternar `prefers-color-scheme` entre `light` y `dark` cambiaran automáticamente todas las superficies, textos y controles.

## 3. Navegación móvil accesible sin JavaScript propio y logotipo adaptativo
* **Consulta:** Cómo implementar un menú desplegable móvil operable con teclado sin escribir JavaScript propio y cómo resolver que el logotipo SVG cambie de color entre modo claro y oscuro.
* **Respuesta y aprendizaje:** Se utilizaron las etiquetas nativas `<details>` y `<summary>` para el menú móvil (ocultando el marcador por defecto en WebKit con `summary::-webkit-details-marker`), apilando los enlaces en columna (`flex-col`) con altura táctil mínima de `44px`. Para el logotipo, en lugar de enlazarse con `<img>`, se incrustó el `<svg>` directamente en el HTML aplicando `fill="currentColor"` a los textos de marca.
* **Aplicación y verificación:** Se probó el menú en `320 px` y `375 px` navegando únicamente con `Tab` y `Enter` sin desbordamiento horizontal, y se verificó que el logotipo heredara `--text` en ambos temas.

## 4. Degradados de portada y tipografía condensada en métricas
* **Consulta:** Cómo lograr el resplandor superior derecho en `.portada-hero` para ambos temas y cómo aplicar la tipografía `Barlow Condensed` a los números de las métricas sin usar encabezados `<h4>`.
* **Respuesta y aprendizaje:** Se combinó un `radial-gradient` usando `color-mix(in srgb, var(--accent) 26%, transparent)` sobre un `linear-gradient` entre `--tint` y `--bg`. Para los números grandes de las métricas (`12`, `8`, `72%`, `2`) se mantuvieron etiquetas `<p>` por jerarquía semántica, aplicando la variable de fuente con `font-[var(--title)]`.
* **Aplicación y verificación:** Se verificó el degradado en las tres portadas en tema diurno y oscuro, manteniendo la jerarquía semántica correcta (`<h1>` → `<h2>` → `<h3>`).

## 5. Semántica HTML5 en testimonios, listas de servicios y jerarquía de encabezados
* **Consulta:** Qué etiquetas semánticas usar para los testimonios ficticios de `index.html` y revisión del código HTML de `servicios.html` antes de fusionar la rama.
* **Respuesta y aprendizaje:** Cada testimonio se estructuró con `<figure>`, `<blockquote>` para la cita y `<figcaption>` para el autor y negocio; además, en las portadas de proyectos se dejó `alt=""` vacío para no duplicar la lectura del título inmediato. En `servicios.html` se detectó y corrigió un segundo `<h1>` en el catálogo (pasándolo a `<h2>`) y listas `<ul>` que habían quedado anidadas dentro de etiquetas `<p>`.
* **Aplicación y verificación:** Se validó la estructura limpia de `index.html` y `servicios.html`, confirmando que los lectores de pantalla omiten los íconos decorativos marcados con `aria-hidden="true"`.

## 6. Validación nativa y variables de color en los campos de `contacto.html`
* **Consulta:** Revisión de la estructura de dos columnas de `contacto.html`, corrección del color de relleno de los campos (`input`, `select`, `textarea`) y funcionamiento de la validación nativa del navegador.
* **Respuesta y aprendizaje:** Se aclaró que la variable `--control` corresponde al color del borde de los campos y no a su relleno, por lo que se asignó `background-color: var(--bg)` y `border: 1px solid var(--control)`. Además, en el HTML se envolvió cada pareja de `<label>` + campo en su propio contenedor `<div>` dentro del Grid de dos columnas y se asignaron valores no vacíos (`value="..."`) a las opciones válidas de los `<select>` para que `required` evaluara correctamente.
* **Aplicación y verificación:** Se probó el botón *Comprobar formulario* con campos vacíos, formatos de correo inválidos y selección de opciones, verificando la activación nativa de las alertas del navegador y el borde `--invalid` en `:user-invalid`.

## 7. Resolución de conflictos en Git y documentación del proyecto
* **Consulta:** Cómo resolver conflictos de fusión entre `develop` y las ramas `feature/*` (eliminación de ruta duplicada `assests/` y salida del editor Vim durante `git merge`), además de estructurar `BITACORA.md`, `README.md` y `PROMPTS.md`.
* **Respuesta y aprendizaje:** Se limpió el archivo duplicado con `git rm`, se utilizaron mensajes directos con `git merge develop -m "..."` para evitar bloqueos en Vim, y se consolidaron las etapas en `BITACORA.md` junto con el `README.md` de entrega.
* **Aplicación y verificación:** Se verificó el historial de *commits* convencionales (`git log --oneline`) y la integración ordenada mediante *Pull Requests* hacia `develop` y `main`.