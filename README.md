# OpoSanidad · Estudio TREBEP

Aplicación web estática para preparar Administrativo C1 y Auxiliar Administrativo C2. Funciona sin instalar aplicaciones, servidor propio ni cuenta de usuario. El texto consolidado descargado del BOE acompaña la web en `trebep.json`, así que puede consultarse sin conexiones externas después de cargar la página.

## Publicación gratuita en GitHub Pages

Los archivos deben estar en la raíz del repositorio: `index.html`, `styles.css`, `app.js` y `trebep.json`.

1. Abre **Settings → Pages** en el repositorio.
2. En **Build and deployment**, elige **Deploy from a branch**.
3. Selecciona la rama `main` y la carpeta `/ (root)` y pulsa **Save**.
4. Al terminar la compilación, GitHub mostrará la dirección pública en esa pantalla.

## Cobertura y preguntas

`trebep.json` contiene el texto del articulado consolidado descargado de la [fuente oficial del BOE](https://www.boe.es/buscar/act.php?id=BOE-A-2015-11719), cuya última actualización indicada es la publicada el 25/11/2026. Incluye 101 artículos (1–100 y 47 bis), sus apartados, títulos y capítulos, y las notas de modificación disponibles en la consolidación. La aplicación permite buscar, consultar y abrir cada artículo en el BOE.

El test inicial del Título I incluye 20 preguntas específicas. Para los demás bloques, la aplicación prepara tests de 20 preguntas usando apartados literales del artículo consolidado como respuesta correcta y apartados de otros artículos como distractores. Si un artículo o capítulo no contiene 20 apartados distintos, completa el test con preguntas de repaso del mismo título; la pantalla indica cuántas se añaden. Así se mantiene el texto legal como fuente y no se inventan reglas.

## Progreso y privacidad

El historial se guarda localmente en el navegador y dispositivo: nota, bloque, respuestas elegidas, errores y respuesta correcta. Usa IndexedDB y conserva un respaldo reducido en el almacenamiento local del navegador. No se envía el progreso a un servidor ni se sincroniza entre dispositivos. Borrar los datos del sitio borra también la copia local.

## Compatibilidad

Diseño adaptable a móviles y ordenadores, con controles nativos, meta viewport y CSS seguro para Safari de iOS. No usa dependencias externas ni rutas absolutas, por lo que funciona bajo la ruta de un repositorio de proyecto de GitHub Pages.
