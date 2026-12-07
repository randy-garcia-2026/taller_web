# PROGRESO: Taller Web

Última actualización: 7 de diciembre de 2026.

## Dónde quedamos

La página está completa y funcionando (10 secciones, versión de escritorio y de celular), con el logo del taller, secciones plegables en celular y, desde hoy, un rediseño visual más marcado (portada con foto grande, franja roja de cifras y Cotización en negro). Git queda limpio al cerrar la sesión. Los puntos de restauración están en `git log`; el último trae las mejoras visuales de la etapa 14.

## Etapas terminadas

1. Estructura inicial, ficha del negocio (`BRIEF.md`) y fotos de práctica en `img/`.
2. Estructura y textos de las 10 secciones, y primera versión de la página.
3. Ajustes de barra superior, titular de portada, marcas [EJEMPLO] y número de WhatsApp en un solo lugar.
4. Revisión visual en Chrome (escritorio y celular): estructura y formato adecuados.
5. Mejoras de celular: fotos del proceso, menos espacio en blanco y marcas [EJEMPLO] más legibles (punto 12).
6. Más separación entre letras y palabras en "Por qué elegirnos", verificado a 320, 360 y 390 px (punto 13).
7. Auditoría de calidad y correcciones aprobadas: colores en variables y mensaje de WhatsApp sin doble punto (punto 14).
8. Logo oficial del taller (JG, `img/logo-jg.jpg`) en la barra superior y como ícono de la pestaña. No se puso en el pie ni en la portada (punto `7e4cb4b`).
9. Botones plegables en celular (flechita ⌄) en 6 secciones: Servicios, Cómo trabajamos, Resultados, Por qué elegirnos, Opiniones y Ubicación y horario. Con la sección cerrada se ve solo el título y el botón; en Ubicación el botón de WhatsApp queda siempre visible. En computadora y tablet (40 rem o más) todo se ve abierto. Aprobado por el usuario (punto `7e4cb4b`).
10. Cifras de la portada más pequeñas en celular (36 px en vez de 52 px, menos espacio entre ellas). En pantallas de 40 rem o más no cambia.
11. Colores alineados con el logo: las zonas oscuras (barra superior, "Por qué elegirnos" y pie) usan el negro del logo (`--color-negro`, `#010101`). El texto principal pasó a negro suave neutro (`#141414`) y el secundario a gris neutro (`#5a5a5a`). Las líneas y el texto suave sobre fondo oscuro también son grises neutros.

12. Nueva revisión visual en Chrome (escritorio 1280 px y celular 390 px, menú de tres rayas incluido): estructura y formato adecuados, sin desborde horizontal, sin fotos rotas y sin errores en consola. Se redujo el espacio entre palabras de las cifras de "Por qué elegirnos" (de `.18em` a `.05em`).

13. Skills de ayuda copiados de otro proyecto (`Plataforma_Estudiantil`, tal como estaban, con su licencia) a `.claude/skills/`: `seo-audit`, `schema`, `copy-editing`, `cro`, `awesome-accessibility-audit` y `animation-performance`. Son solo consejos en texto: no instalan ni descargan nada. No cambian las reglas de `CLAUDE.md` (estilo sobrio, sin degradados ni neón, datos [EJEMPLO]).

14. Mejoras visuales con la skill `frontend-design` (revisadas por capturas, aprobadas por el usuario):
    - Alineaciones: se quitó la sangría de "Cómo trabajamos", el escalón de "Después" y la escalera de Opiniones. El único desfase intencional que queda es el de "Por qué elegirnos" (cuyas cifras ahora se ajustan al ancho para caber en una línea).
    - Resultados: la foto "Después" retocada se cambió por un recuadro neutro punteado [EJEMPLO]. El archivo `img/despues-capo-ejemplo.jpg` quedó sin usar (no se borró).
    - Portada: bloque negro unido a la barra, con el título en blanco, y foto grande a la derecha hasta el borde (en celular, texto arriba y foto abajo).
    - Cifras de la portada: franja de rojo pleno con letras blancas (siguen las 3 en fila).
    - Servicios: foto más grande (columnas 6/5) y fija mientras se lee la lista, solo en computadora.
    - Cotización: fondo negro, con una opinión [EJEMPLO] y la línea "manda una foto por WhatsApp" junto al formulario. Línea fina entre Cotización y el pie.
    - Fondos claros pasados a gris cálido (`--color-papel` `#f3f2f0`, `--color-papel-2` `#e6e4e1`, `--color-linea` `#cfcdc9`).
    - Se decidió dejar el rojo (no el dorado) en botones y números.
    - Esta revisión se hizo leyendo el código y las capturas del usuario: la extensión de Chrome no estaba conectada, así que no se verificó en pantalla por cuenta propia.

15. Versión de celular compacta (7 de diciembre, aprobada por el usuario). Todo en celular (menos de 40 rem); computadora casi no cambia:
    - Portada: título más pequeño, foto más baja, cifras en una sola fila y sin el segundo botón de WhatsApp. El botón "Pedir cotización" es más pequeño y ahora baja a la sección de Cotización de la misma página (en celular y computadora).
    - Servicios: textos cortos en celular (los largos quedan para computadora), iconos de línea en cada servicio (también en computadora, en lugar de los números) y botón de plegar pequeño en la misma fila del título; con la sección cerrada solo se ve el título.
    - Ubicación y horario: la sección se oculta en celular y sus datos pasan al pie (dirección, horario "Lun a vie / Sáb", botón pequeño "Cómo llegar" a Google Maps). En computadora sigue la sección con el mapa.
    - Cotización: Nombre y teléfono lado a lado, campos más bajos, textos de arriba más cortos.
    - Pie: más compacto, sin descripción en celular, con enlaces a Proceso y Resultados.
    - Proceso: pasos con número, texto e icono en una fila compacta. Resultados: Antes y Después lado a lado, sin pie de foto y con el texto "Algunos trabajos."
    - Se quitaron los botones de plegar en Proceso, Resultados, Opiniones y Ubicación (solo Servicios conserva el suyo).
    - Fotos de Resultados ampliables al tocarlas (ventana con X, Esc o toque fuera para cerrar), en `js/main.js` sección 5. La foto actual mide 399 px; para verla realmente grande hay que subir fotos de mayor resolución (unos 1200 px).
    - Computadora: menos espacio en blanco entre Servicios y Ubicación.
    - Se quitó el botón de WhatsApp de la barra superior (celular y computadora). Los enlaces a `js/main.js` llevan `?v=2` para evitar que el navegador use una copia vieja; subir el número si se cambia el archivo.

## Decisiones del 21 de noviembre

- Usar el logo JG en la barra superior.
- Pasar las zonas oscuras al negro del logo y el texto a negro suave y gris neutro (sin negro puro en textos).
- Achicar las cifras de la portada en celular.
- Hacer la página de celular menos larga con secciones plegables, para que el contacto rápido quede a la mano.
- Dejar Cotización, la portada y la barra con WhatsApp siempre visibles.

## Pendiente o a medias

- La foto del "después" en Resultados ya existe (cofre con pintura roja) y el mapa de Ubicación ya muestra la Zona 12 de Google. Ambos siguen marcados [EJEMPLO]: falta la foto real del trabajo y el mapa con la dirección real del taller.
- **Nombre del taller:** la página dice "Taller Web" y el logo dice "JG". Falta decidir si se deja así, si el logo va solo o si se cambia el nombre.
- **Revisar el rediseño en pantalla:** mirar en computadora y celular la portada nueva (el título puede quedar en 4 líneas en pantallas medianas) y la franja roja (si el rojo pleno resulta fuerte, oscurecerlo o hacerla más delgada).
- **Propuestas aún sin aplicar** (de las revisiones de accesibilidad y conversión): enlazar el aviso de error del formulario con su campo (`aria-describedby`), dejar el logo sin texto alternativo porque el nombre ya está al lado, botón "Llamar" en celular, sección de preguntas frecuentes (solo con datos [EJEMPLO]), mover "Resultados" justo después de Servicios, campo opcional "Marca y año del carro". Opciones de diseño no aplicadas: títulos gigantes y antes/después deslizable (esta última necesita una foto real del "después").
- **Archivo sin usar:** `img/despues-capo-ejemplo.jpg` (y su `.svg`). Borrarlos requiere aprobación del usuario.
- **GitHub:** los puntos de restauración nuevos no se han subido al repositorio `uniformes`. El `git push` falló por falta de credenciales en la terminal. Hacerlo desde VS Code (Sincronizar cambios) o con `git push origin main` en tu terminal.
- Todos los datos siguen siendo de práctica [EJEMPLO]: teléfonos, dirección, horario, opiniones y cifras.
- Los números de ejemplo tienen formato real de Guatemala: el botón de WhatsApp y el formulario abren un chat con ese número. Para probar el formulario, usar un número propio en `NUMERO_WHATSAPP` (`js/main.js`).

- **Celular sin botón de WhatsApp arriba:** quedó solo en el formulario y el pie. Si hace falta, devolver el botón "Escribir por WhatsApp" a la portada en celular.

## Siguiente paso para mañana

Decidir el nombre del taller (Taller Web o JG). Revisar el rediseño de hoy en computadora y en el celular real (incluidos los botones plegables) y elegir cuáles de las propuestas pendientes aplicar.

## Para retomar

- Servidor para ver la página: desde la carpeta `taller_web`, `python3 -m http.server 8010` y abrir `http://localhost:8010`. El puerto 8000 lo usa otro proyecto (Uniformes Eli), así que no usarlo. Si no se ven los cambios, recargar sin caché con `Ctrl + Shift + R`.
- Archivos de la página: `index.html`, `css/estilos.css`, `js/main.js`.
- Botones plegables: se marcan con `data-plegable="nombre"` en `index.html`. El código está en la sección 4 de `js/main.js` y el estilo en la 13b de `css/estilos.css`.
