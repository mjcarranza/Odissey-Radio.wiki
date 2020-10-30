Se desarrolló una aplicación de escritorio llamada Odissey Radio Player para visualizar metadata y reproducir canciones. Esta consume un dataset de canciones el cual se nos fue proporcionado para utilizarlo como la base de datos del proyecto y consiste en una serie de archivos CSV con metadata y algunas colecciones de audio.

La interfaz de usuario permite cargar la biblioteca y mostrar las canciones agrupadas por artista. También provee una opción para cargarcompletamente todos los archivos de audio a la interfaz. Las canciones se muestran en un List View que puede crecer sin límites.

El usuario puede seleccionar cualquier canción y reproducirla. Además es posible para el usuario pausar, adelantar y atrasar la canción así como mostrar la información de la misma.

Odissey Radio Player es escalable y para mantener una experiencia de usuario óptima y evitar sobrecargar la memoria del dispositivo en que se utiliza, los resultados se paginan de forma que solo 3 páginas de datos se mantengan en memoria y en la interfaz gráfica en cualquier momento. El tamaño de cada página dependen del tamaño de la ventana. Cuando el usuario hace scroll hacia arriba o hacia abajo, se cargan nuevas páginas y se descargan las páginas no visibles.

La aplicación tiene un modo de no paginación, en el que se carga todo el dataset. 
También se muestra el uso de memoria que tiene la aplicación y cómo se reduce al usar el modo de paginación.