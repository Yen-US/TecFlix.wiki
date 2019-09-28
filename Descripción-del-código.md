#  Descripción de las estructuras de datos desarrolladas.

## Lista Enlazada
Se implemento una lista enlazada en la que se almacenan objetos pelicula, principalmente se almacenan las que se van leyendo del archivo .csv, es decir se lee la información del archivo, se almacena en un objeto pelicula por medio del setter del dato a almacenar y luego se almacena tal pelicula en la lista.
Después se toma esa lista para formar páginas, ya sean anteriores, actuales o siguientes, las cuales como ya se menciono contienen peliculas que luego por medio de getters se obtiene sus atributos necesarios.

#  Descripción detallada de los algoritmos desarrollados.

## Algoritmo para resolver problema de data con comas
Se detecto que algunos datos presentes en el dataset presentaban comas, lo cual generaba conflicto ya que se detecto tambien que entre datos se utilizaba el mismo simbolo para distinguir entre ellos, por lo tanto se implemento un algoritmo en el que se detecta si el dato empieza con comillas "" y se concatena a los datos que vienen seguidos por las comas y asi evitar conflictos de lectura de data

## Algoritmo para obtener URL de imagen y trailer
En ambos casos se detecto que en .html en el cual estaba almacenada toda la pagina de IMDb se repetian palabras antes de los url, por lo tanto se decidio almacenar el .html en un string y por medio de `std::string.find() y std::string.substr()` se podia encontrar tales patrones en todos los IMDb y luego tomar lo que seguia de eso y separarlo por medio del substr().

## Algoritmo para pasar de número de pagina a numero de pelicula
Principalmente utilizado en la paginación, este algoritmo resolvio el problema de como manejar las peliculas sin tener que hacer un array de los numeros que estarian en pagina, se hizo multiplicando el numero de pagina por la cantidad de peliculas que se encuentran en cada pagina, y para encontrar todas las pertenecientes a cada pagina solo se itera con limite de las peliculas por pagina y se suma al numero inicial ese iterador, para si obtener todas las peliculas de la pagina ingresada