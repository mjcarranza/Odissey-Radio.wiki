Se debe desarrollar una aplicación para visualizar metadata y reproducir canciones. Es una aplicación de escritorio que consume un dataset de canciones. Dicho dataset se descarga de https://github.com/mdeff/fma donde se proveen archivos CSV con metadata y algunas colecciones de archivos de audio.

La interfaz debe permitir cargar la biblioteca y muestra las canciones agrupadas por artista. También provee la opción de mostrarlas todas. Las canciones se muestran en un List View que puede crecer sin límites.

El usuario debe poder seleccionar cualquier canción y reproducirla. Debe ser posible pausar y resumir la canción así como mostrar la información de la misma. Es posible también adelantar o atrasar la canción.

Odissey Radio es escalable y para mantener una experiencia de usuario óptima y evitar sobrecargar la memoria del cliente, los resultados se paginan de forma que solo 3 páginas se mantengan en memoria y en la interfaz gráfica en cualquier momento. El tamaño de cada página dependen del tamaño de la ventana. Cuando el usuario hace scroll hacia arriba o hacia abajo, se cargan nuevas páginas y se descargan las páginas no visibles.

La aplicación tiene un modo de no paginación, en el que se carga todo el dataset. Debe mostrarse, el uso de
memoria y que se muestre claramente cómo se reduce al usar paginación.