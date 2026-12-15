# OpoSanidad · Estudio TREBEP

Aplicación web estática en español para practicar preguntas tipo test del TREBEP. Funciona en navegador, sin instalación, servidor ni base de datos. El progreso se guarda en el almacenamiento local del navegador.

## Publicación gratuita en GitHub Pages

1. Crea un repositorio público en GitHub.
2. Sube `index.html`, `styles.css` y `app.js` a la raíz del repositorio.
3. Abre **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**, elige `main` y la carpeta `/ (root)`, y pulsa **Save**.
5. GitHub mostrará la dirección de la web cuando termine el despliegue.

No usa rutas absolutas ni herramientas de compilación; funciona también bajo la ruta de un repositorio de proyecto.

## Contenido y fuente

El banco inicial incluye un test de 20 preguntas sobre el Título I, artículos 1 a 7. Cada pregunta muestra su fundamento y enlace al artículo del BOE después de corregir. La fuente es el [texto consolidado del TREBEP en el BOE](https://www.boe.es/buscar/act.php?id=BOE-A-2015-11719), cuya página indica actualización publicada el 25/11/2026. La consolidación BOE es informativa; para uso jurídico debe consultarse la publicación oficial.

**Cobertura pendiente:** esta entrega todavía no incluye preguntas de los Títulos II–VIII, artículos 8–100, disposiciones, bloques por capítulo/título completos ni simulacros generales completos. No se presentan preguntas de esos bloques como si estuvieran validadas.

## Compatibilidad y datos

Diseño adaptable a móvil, incluido Safari en iOS, con controles nativos de selección, meta viewport y sin dependencias externas. Las notas e historial se guardan en `localStorage` del mismo navegador y dispositivo; borrar los datos del sitio los elimina.
