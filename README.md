# OpoSanidad · Administrativo C1 y Auxiliar C2

Aplicación web estática para preparar oposiciones de la Conselleria de Sanidad. Funciona en móvil, tablet y ordenador, sin instalar aplicaciones, servidor ni base de datos. El progreso se guarda localmente en cada dispositivo.

## Publicación en GitHub Pages

Los archivos necesarios deben estar en la raíz del repositorio: `index.html`, `styles.css`, `app.js`, `trebep.json` y `constitucion.json`.

1. Abre **Settings → Pages** en el repositorio.
2. En **Build and deployment**, elige **Deploy from a branch**.
3. Selecciona la rama `main` y la carpeta `/ (root)` y pulsa **Save**.
4. GitHub publicará la web en la dirección que muestra esa pantalla.

## Temarios y fuentes

La aplicación permite elegir entre:

- **TREBEP**: texto consolidado descargado del [BOE](https://www.boe.es/buscar/act.php?id=BOE-A-2015-11719). Incluye sus 101 artículos (1–100 y 47 bis), estructura por títulos y capítulos, apartados y notas de modificación.
- **Constitución Española**: texto consolidado descargado del [BOE](https://www.boe.es/buscar/act.php?id=BOE-A-1978-31229), con los 169 artículos y su organización por títulos y capítulos. La última actualización indicada por el BOE es la publicada el 20/05/2026.

Cada bloque ofrece cinco modelos de 20 preguntas con tres opciones A, B y C. Se puede practicar por artículo, capítulo y título, en tests acumulativos y simulacros generales. La aplicación genera preguntas desde los apartados del texto legal y muestra la referencia al BOE al corregir. Cuando un artículo no aporta 20 apartados distintos, se completa el test con repaso de otros artículos y se indica en pantalla. El modelo 1 del Título I del TREBEP contiene preguntas específicas revisadas.

Para el estilo de oposición se consultó el [cuestionario oficial de Auxiliar Administrativo/a del CHGUV de 2024](https://chguv.san.gva.es/documents/d/chguv/co-36-22-auxiliar-administrativo). Las preguntas de la aplicación son originales; el contenido legal procede de las fuentes oficiales enlazadas.

## Progreso y privacidad

El historial guarda notas, modelos, respuestas, errores y artículos practicados en el almacenamiento local de ese navegador. No se envía a un servidor ni se sincroniza entre dispositivos. Borrar los datos del sitio elimina la copia local.

## Compatibilidad

Diseño adaptable a móviles y ordenadores, con controles nativos, meta viewport y estilos compatibles con Safari de iOS. Los recursos se cargan desde archivos del propio repositorio, por lo que funciona bajo la ruta de GitHub Pages.