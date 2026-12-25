# App VALPEST

**VP / VALPEST / ARQUITECTO**

Aplicación web para preparar los vídeos de arquitectura de VALPEST en cuatro pasos:

1. **LIMPIEZA** — adapta cualquier imagen a formato vertical 9:16 y genera el prompt para quitarle la interfaz de cualquier red social, dejando una imagen limpia lista para el siguiente paso.
2. **ELEMENTOS** — delimita con una línea roja la zona a trabajar y, con ayuda de la IA, identifica los elementos arquitectónicos, de diseño y decoración dentro de esa zona, creando la lista en secuencia de descomposición.
3. **DESCOMPOSICIÓN** — genera la secuencia numerada de prompts que retiran los elementos de la lista uno a uno dentro de la zona delimitada.
4. **COMPLEMENTO** — genera tres versiones de la imagen inicial con todos los elementos: boceto a lápiz de punta fina, boceto a colores en tonalidades pasteles y dibujo técnico esquemático con cotas de algunos elementos de la descomposición.

Es una primera versión para ir probándola y seguir ajustándola, modificándola e incluyendo más funciones.

## Cómo usarla

- **En local:** abre `index.html` en tu navegador. No necesita servidor ni instalación.
- **En GitHub Pages:** sube este repositorio a GitHub y activa Pages sobre la rama principal; la app se servirá desde `index.html`.

En las **cuatro pestañas**, tocar cualquier imagen la abre a **pantalla completa**: amplía con dos dedos (pellizco), arrastra para moverte, doble toque para acercar y cierra con la **✕** de la esquina superior derecha. En ELEMENTOS, donde el lienzo se usa para dibujar la línea roja, el botón **Ver en grande** abre esa imagen.

Todo funciona en el navegador: las imágenes no se suben a ningún servidor. El nombre del proyecto, los elementos, su orden, el progreso y las líneas rojas se guardan localmente en el navegador (`localStorage`).

## Paso 1 · LIMPIEZA

**Limpieza automática:** sube la imagen en esa sección y pulsa **LIMPIAR**: la app la procesa a vertical 9:16 (1080×1920) sin deformar el diseño —fondo desenfocado si es más ancha, recorte centrado si es más alta—, copia el prompt de limpieza y te deja descargarla o pasarla directamente a ELEMENTOS. En esta versión portable, quitar la interfaz de red social con IA se hace pegando ese prompt en tu IA junto con la imagen; en la app de Muse la limpieza con IA también es automática con el botón LIMPIAR.

**Modo manual con prompt** (se mantiene para usarlo en otra IA):

1. Sube cualquier imagen (selector o arrastrar y soltar), también una captura de una red social.
2. Adáptala a 9:16 sin deformarla:
   - **Recorte**, o
   - **Ampliación de fondo desenfocado**.
   - Ajusta **zoom** y **posición horizontal/vertical** con los controles.
3. Descarga la **base 1080×1920 en PNG**.
4. Copia el **prompt de limpieza** y ejecútalo en tu editor de imágenes con IA: quita toda la interfaz de red social (iconos, botones, barras, textos de la app) reconstruyendo la escena tapada, manteniendo diseño, encuadre y luz.
   - Las **marcas de agua y nombres de autor** solo se incluyen en el prompt si marcas la casilla confirmando que la imagen es tuya o tienes permiso. Si no la marcas, el prompt preserva la atribución.
5. Sube de vuelta la **imagen ya limpia** para pasar al paso 2 · ELEMENTOS (o usa directamente la base 9:16).

## Paso 2 · ELEMENTOS

1. En **Zona a trabajar**, dibuja la **línea roja** delimitando la zona donde la IA debe identificar los elementos, con **rectángulo** o **trazo libre cerrado**, con ratón o con el dedo. Puedes deshacer y borrar líneas, y descargar la imagen marcada.
2. Copia el **prompt de identificación** y ejecútalo en tu IA junto con la imagen marcada: identificará los elementos arquitectónicos, de diseño y decoración dentro de la línea roja, ordenados en secuencia de descomposición (de la última capa decorativa a la estructural), un elemento por línea.
3. Pega la **lista devuelta por la IA** y pulsa **Crear la lista de elementos**. Revisa la lista: corrige nombres, reordena (↑/↓), elimina lo que sobre o añade elementos a mano.
4. Con la lista lista, pasa al paso 3 · DESCOMPOSICIÓN.

## Paso 3 · DESCOMPOSICIÓN

1. La app genera la **secuencia numerada de prompts** listos para copiar, un prompt por elemento de la lista, que retira solo ese elemento dentro de la línea roja, mantiene intacto lo de fuera, el encuadre, la perspectiva y la luz, elimina la línea roja de la salida y reconstruye la superficie que había detrás. No hay prompt final automático: la secuencia termina con el último elemento de la lista.
2. Para cada elemento, pulsa **Eliminar elemento**: la app copia el prompt y descarga la **imagen anterior de la secuencia** (la limpia en el primer paso; el resultado aprobado del paso anterior en los demás) para ejecutarlo en tu IA. En la app de Muse la eliminación también es automática dentro de la app.
3. **Sube el resultado**, revísalo y pulsa **Aprobar resultado**: se activa la casilla **HECHO**, avanza el progreso y esa imagen queda como la anterior del siguiente paso.
4. **Exporta todos los prompts** (limpieza + identificación + lista + descomposición + complemento) a un archivo `.txt`.

## Paso 4 · COMPLEMENTO

Tres tarjetas, una por versión, todas sobre la **imagen inicial con todos los elementos** y en el mismo encuadre 9:16:

1. **Boceto a lápiz de punta fina** — trazo fino de grafito sobre papel blanco, sin color ni cotas.
2. **Boceto a colores pastel** — línea delicada con los colores originales suavizados a tonalidades pasteles.
3. **Dibujo técnico esquemático** — líneas de plano simplificadas, acotando algunos de los elementos trabajados en DESCOMPOSICIÓN con cotas esquemáticas rotuladas con el nombre de cada elemento, sin cifras de medidas inventadas.

En cada tarjeta, **Generar** copia el prompt y descarga la imagen inicial para ejecutarlo en tu IA (en la app de Muse la generación también es automática dentro de la app); también puedes **copiar el prompt**, **subir el resultado** para guardarlo en la tarjeta y **descargarlo**.

El botón **Reiniciar proyecto** borra, con confirmación, los datos guardados en el navegador.

## Limitaciones de esta versión

- La **identificación de los elementos** la hace tu IA mediante el prompt de identificación que genera la app (esta versión portable no analiza la imagen por sí misma): tú pegas la lista devuelta y la revisas.
- La limpieza y la descomposición se ejecutan mediante los **prompts generados**, en el editor de imágenes con IA que uses.
- Las imágenes originales no se guardan en el navegador (solo miniaturas comprimidas de los resultados, si hay espacio); al recargar la página hay que volver a subir la imagen de trabajo.

## Estructura

- `index.html` — la app completa, autocontenida (CSS y JavaScript en línea, sin recursos externos).
- `README.md` — este documento.
