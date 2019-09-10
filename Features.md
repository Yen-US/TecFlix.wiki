* El programa permite visualizar metadata y trailers de películas o series de televisión.
* Es una aplicación de escritorio que consume un dataset de películas y la acomoda en una initerfaz grafica con sus respectivos posters y trailes, tomados del mismo dataset almacenado en un archivo .csv.
* Además en ese mismo dataset se encuantran links a IMDB, os cuales la aplicación sigue y toma de ahi mismo los trailers y posters.
* El dataset de peliculas puede crecer considerablemente por lo tanto, la aplicación TecFlix es escalable.
* Además mantiene la experiencia de usuario óptima al no sobrecargar la memoria con tal información, por lo tanto, los resultados se paginan de forma que solo 3 páginas se mantengan en memoria (y en la interfaz gráfica) en cualquier momento: la página anterior, la página actual y la página siguiente.
* La aplicación tiene dos modos en el que muestra el listado de películas: paginación tradicional y scroll infinito, en los cuales respectivamente se muestra un paginador con números que permite al usuario avanzar entre páginas haciendo click en los números de página por otra parte,el modo de scroll infinito, se monitorea el evento de scroll. Cuando el usuario hace scroll hacia arriba o hacia abajo, se cargan nuevas páginas y se descargan las páginas no visibles.
* En el programa cada tarjeta para cada película tiene un tamaño fijo dependiendo del nivel de zoom (se puede hacer zoom en la interfaz gráfica).
* Además considerando el tamaño de la ventana, se calcula dinámicamente la cantidad de tarjetas que puede ver el
usuario sin hacer scroll.
* La aplicación tiene un modo de no paginación, en el que se carga todo el dataset.
* Ademas calcula dinamicamente el uso de memoria (dentro de la aplicación) y se puede ver el cambio notable cuando se intercambia entre modos.