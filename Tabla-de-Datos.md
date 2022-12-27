1. 
Nombre de la columna: index | Tipo de dato: Numero Entero | Propósito: Indicar el orden de las películas en el dataset en cuestión.| Observaciones: 
***
2. 
Nombre de la columna: budget | Tipo de dato: Numero Entero | Propósito: Indicar el presupuesto utilizado para la producción de la película.
| Observaciones: Algunos datos son 0, dato que no puede ser cierto, por lo tanto observamos que hay datos faltantes en el dataset.

***

3. 
Nombre de la columna: genres 
| Tipo de dato: Cadena de texto
| Propósito: Indicar el o los géneros a los que esta asociada la película.
| Observaciones:

***

4. 
Nombre de la columna: homepage
| Tipo de dato: Cadena de texto
| Propósito: Indicar el link web al que se puede acceder para obtener información de la película.
| Observaciones: Hay algunos valores vacios, por lo que deducimos que muchas peliculas no tienen pagina web o no han proporcionado esa informacion.

***

5. 
Nombre de la columna: id
| Tipo de dato: Numero Entero
| Propósito: Indicar el numero de identificación con el que se puede denominar a la película.
| Observaciones: Con este identificativo se puede reemplazar al nombre de la película para hacer búsquedas en cuestión.

***

6. 
Nombre de la columna: keywords
| Tipo de dato: Cadena de texto
| Propósito: Proporcionar las palabras clave con las que se puede resumir la película.
| Observaciones: 

***

7. 
Nombre de la columna: original_language
| Tipo de dato: Cadena de texto
| Propósito: Indicar el idioma original en el que se ha producido la película.
| Observaciones:

***

8. 
Nombre de la columna: original_title
| Tipo de dato: Cadena de texto
| Propósito: Indicar el titulo original de la película cuando empezó a producirse en su idioma original.
| Observaciones:

***

9. 
Nombre de la columna: overview
| Tipo de dato: Cadena de texto
| Propósito: Resumir en un pequeño párrafo la trama de la película.
| Observaciones: Hay ciertos espacios con vacíos o números, cuidado al momento de tratar los datos.

***

10. 
Nombre de la columna: popularity
| Tipo de dato: Numero Real 
| Propósito:
| Observaciones:

***

11. 
Nombre de la columna: production_companies
| Tipo de dato: Archivo Json
| Propósito: Indicar las diferentes compañías que trabajaron en la producción de la película.
| Observaciones: Las compañías vienen acompañadas de su respectivo identificativo.

***

12. 
Nombre de la columna: production_countries
| Tipo de dato: Archivo Json
| Propósito: Indicar los diferentes paises que se vieron involucrados en la producción de la película.
| Observaciones: Los paises vienen acompañados de su identificativo y siglas respectivas.

***

13. 
Nombre de la columna: release_date
| Tipo de dato: Cadena de texto
| Propósito: Indicar la fecha exacta en que la película fue emitida por primera vez. 
| Observaciones: Esta cadena de texto es tipo fecha, seguramente deba ser tratada diferente a los demás campos con cadenas de texto.

***

14. 
Nombre de la columna: revenue
| Tipo de dato: Numero Entero
| Propósito: Indicar la recaudación total que tuvo la película mientras se emitió a nivel internacional.
| Observaciones:

***

15. 
Nombre de la columna: runtime
| Tipo de dato: Numero Entero
| Propósito: Indicar el tiempo de duración de la película.
| Observaciones: El tiempo esta indicado en minutos.

***

16. 
Nombre de la columna: spoken_languages
| Tipo de dato: Archivo Json
| Propósito: Indicar los diferentes idiomas en los que la película se emitió a nivel internacional.
| Observaciones: Los pauses vienen acompañados de un identificativo y sus siglas en minúsculas.

***

17.
Nombre de la columna: status
| Tipo de dato: Cadena de texto
| Propósito: Indicar el estado actual de la película.
| Observaciones: Aunque la mayoría de películas se encuentran en estado Released (o Emitida) hay ciertas variaciones.

***

18. 
Nombre de la columna: tagline
| Tipo de dato: Cadena de texto
| Propósito: Indicar cual es el eslogan de la película.
| Observaciones:

***

19. 
Nombre de la columna: title
| Tipo de dato: Cadena de texto
| Propósito: Indicar el titulo de la película en el momento en que fue emitida en su idioma original. 
| Observaciones: Puede diferenciarse de la columna "original_title" ya que este titulo fue con el que se estreno. 

***

20. 
Nombre de la columna: vote_average
| Tipo de dato: Numero Real 
| Propósito: Indicar la calificación que se le proporciono a la película con una calificación máxima de 10.
| Observaciones:

***

21. 
Nombre de la columna: vote_count
| Tipo de dato: Numero Entero
| Propósito: Indicar el numero de votantes para determinar la calificacion expresada en la anterior columna. 
| Observaciones:

***

22. 
Nombre de la columna: cast
| Tipo de dato: Cadena de texto 
| Propósito: Indicar los nombres de los actores que interpretaron en la película.
| Observaciones: Los nombres no están divididos correctamente, no tienen separadores.

***

23.
Nombre de la columna: crew
| Tipo de dato: Archivo Json
| Propósito: Indicar los participantes tras camaras que participaron en la produccion de la pelicula. 
| Observaciones: El archivo Json incluye el nombre, genero, departamento en el que trabaja, su trabajo y un identificativo.

***

24. 
Nombre de la columna: director
| Tipo de dato: Cadena de texto
| Propósito: Indicar el nombre del director encargado de la pelicula
| Observaciones:
