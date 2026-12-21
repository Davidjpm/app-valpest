# App VALPEST

**VP / VALPEST / ARQUITECTO**

Aplicación web para preparar los vídeos de arquitectura de VALPEST en dos pasos:

1. **LIMPIEZA** — adapta cualquier imagen a formato vertical 9:16 y genera el prompt para quitarle la interfaz de cualquier red social, dejando una imagen limpia lista para el siguiente paso.
2. **DESCOMPOSICIÓN** — delimita con una línea roja el espacio a trabajar y genera la secuencia numerada de prompts que retiran los elementos uno a uno, hasta llegar a la pared en blanco.

Es una primera versión para ir probándola y seguir ajustándola, modificándola e incluyendo más funciones.

## Cómo usarla

- **En local:** abre `index.html` en tu navegador. No necesita servidor ni instalación.
- **En GitHub Pages:** sube este repositorio a GitHub y activa Pages sobre la rama principal; la app se servirá desde `index.html`.

Todo funciona en el navegador: las imágenes no se suben a ningún servidor. El nombre del proyecto, los elementos, su orden, el progreso y las líneas rojas se guardan localmente en el navegador (`localStorage`).

## Paso 1 · LIMPIEZA

1. Sube cualquier imagen (selector o arrastrar y soltar), también una captura de una red social.
2. Adáptala a 9:16 sin deformarla:
   - **Recorte**, o
   - **Ampliación de fondo desenfocado**.
   - Ajusta **zoom** y **posición horizontal/vertical** con los controles.
3. Descarga la **base 1080×1920 en PNG**.
4. Copia el **prompt de limpieza** y ejecútalo en tu editor de imágenes con IA: quita toda la interfaz de red social (iconos, botones, barras, textos de la app) reconstruyendo la escena tapada, manteniendo diseño, encuadre y luz.
   - Las **marcas de agua y nombres de autor** solo se incluyen en el prompt si marcas la casilla confirmando que la imagen es tuya o tienes permiso. Si no la marcas, el prompt preserva la atribución.
5. Sube de vuelta la **imagen ya limpia** para pasar al paso 2 (o usa directamente la base 9:16).

## Paso 2 · DESCOMPOSICIÓN

1. Dibuja la **línea roja** delimitando el espacio a trabajar, con **rectángulo** o **trazo libre cerrado**, con ratón o con el dedo. Puedes deshacer y borrar líneas, y descargar la imagen marcada.
2. Registra los **elementos dentro de la zona en orden de retirada** (de la última capa decorativa a la estructural): uno a uno o pegando una lista, un elemento por línea. Puedes editarlos, reordenarlos (↑/↓) y eliminarlos.
3. La app genera la **secuencia numerada de prompts** listos para copiar:
   - Un prompt por elemento, que retira solo ese elemento dentro de la línea roja, mantiene intacto lo de fuera, el encuadre, la perspectiva y la luz, elimina la línea roja de la salida y reconstruye la superficie que había detrás.
   - Un **prompt final** que deja la **pared en blanco** dentro de la zona delimitada.
4. Marca cada paso como **hecho** (con barra de progreso) y, si quieres, sube la **imagen resultante** de cada paso como miniatura para seguir la cadena.
5. **Exporta todos los prompts** (limpieza + descomposición) a un archivo `.txt`.

El botón **Reiniciar proyecto** borra, con confirmación, los datos guardados en el navegador.

## Limitaciones de esta versión

- La **identificación de los elementos** la hace el usuario: la app no analiza la imagen con IA.
- La limpieza y la descomposición se ejecutan mediante los **prompts generados**, en el editor de imágenes con IA que uses.
- Las imágenes originales no se guardan en el navegador (solo miniaturas comprimidas de los resultados, si hay espacio); al recargar la página hay que volver a subir la imagen de trabajo.

## Estructura

- `index.html` — la app completa, autocontenida (CSS y JavaScript en línea, sin recursos externos).
- `README.md` — este documento.
