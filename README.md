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

Cada bloque permite elegir cinco modelos. Cada modelo presenta 20 preguntas. Los enunciados identifican el artículo y apartado concreto; las preguntas de listas especifican la letra cuyo contenido se pide. Las tres respuestas se muestran completas. Una sola opción reproduce el contenido preguntado, y la corrección explica la referencia legal. Cuando un bloque no aporta 20 preceptos diferentes, se incluyen preguntas de repaso y se indica en pantalla. El primer modelo del Título I contiene preguntas específicas revisadas.

El formato toma como referencia el tipo de enunciado usado en cuestionarios oficiales de procesos selectivos del Consorci Hospital General Universitari de València: preguntas directas ligadas a un artículo, opciones de contenido próximo y formulaciones como «señale la respuesta correcta/incorrecta». Por ejemplo, [cuestionario oficial de Auxiliar Administrativo/a (14/06/2025)](https://chguv.san.gva.es/documents/d/chguv/cuestionario-aux-administrativo) y [cuestionario oficial de Administrativo/a (17/05/2025)](https://chguv.san.gva.es/documents/d/chguv/cuestionario-administrativo). Se mantienen tres alternativas A, B y C conforme al formato pedido para esta aplicación.

## Progreso y privacidad

El historial se guarda localmente en el navegador y dispositivo: nota, bloque, respuestas elegidas, errores y respuesta correcta. Usa IndexedDB y conserva un respaldo reducido en el almacenamiento local del navegador. No se envía el progreso a un servidor ni se sincroniza entre dispositivos. Borrar los datos del sitio borra también la copia local.

## Compatibilidad

Diseño adaptable a móviles y ordenadores, con controles nativos, meta viewport y CSS seguro para Safari de iOS. No usa dependencias externas ni rutas absolutas, por lo que funciona bajo la ruta de un repositorio de proyecto de GitHub Pages.

