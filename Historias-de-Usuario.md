## Historias de Usuario

### #1:
visualizar metadata de peliculas
### #2:
visualizar trailers de peliculas o de series
### #3:
mostrar el poster de peliculas o series
### #4:
ver paginación tradicional en pantalla
### #5:
poder hacer scroll por esas paginas
### #6:
poder cambiar el zoom en pantalla
### #7:
al poder cambiar el zoom se reacomoden las peliculas en pantalla
### #8:
tener un paginador con números
### #9:
tener un modo sin paginación 
### #10:
ver el uso de memoria en ambos modos

## Tareas basadas en Historias de usuario
### #1:
	* cargar un archivo csv con la información de las películas
	* mostrar la información en pantalla
### #2:
	* tomar del archivo csv el URL de IMBD de la pelicula y tomar el trailer
	* presentarlo en la pantalla el trailer
### #3:
	* tomar del archivo csv el URL de IMBD de la pelicula y tomar el poster
	* presentar el poster en la interfaz
### #4:
	* tener paginación en pantalla
	* presentar una pagina en pantalla y tener cargadas la anterior y la siguiente en memoria
### #5:
	* detectar el scroll del mouse como un comando de cambio de pagina
	* cambiar entre ellas, al cambiar cargar en memoria la anterior y la siguiente de la actual
	* eliminar de memoria las que ya no están consecutivas a la actual
### #6:
	* poder cambiar el zoom en pantalla
### #7:
	* calcular dinamicamente la cantidad de peliculas que caben en pantalla
	* presentarlas según el layout previamente calculado
### #8:
	* presentar una lista de numeros en pantalla para cambiar de paginas
	* al cambiar a otro que se ponga al inicio y se presenten 5 numeros mas adelante 
	* tener una flecha que permita navegar en los numeros
### #9:
	* tener un modo sin paginacion en el cual se carga todo el dataset en memoria
	* presentar un boton para cambiar entre ellos
### #10:
	* sumar el uso de memoria tanto de los datos cargados como de la interfaz grafica
	* presentarlo en pantalla y calcularlo a cada pagina
	