***Comparativa de soluciones:***

**Problema:**
    Establecer un orden aleatorio en las casillas y mantener la proporcionalidad pedida

    Parte de las especificaciones del proyecto, era generar un tablero de juego el cual consistia de 3 tipos distintos de casillas, asi como una casilla de inicio y una de final. Asi mismo las un 50% de las casillas debian ser de tipo reto, y el otro 50% debia ser repartido entre casillas de tipo tunel y casillas de tipo trampa, y la posicion de todas estas debia ser aleatoria en el mapa, para que asi cada vez que se iniciara una nueva partida, el mapa de juego cambiara. Por esto nos vimos con el problema de no solo tener que asignar cada tipo de casilla, sino que tambien se debia hacer de manera aleatoria, y este problema se puede solucionar de varias maneras distintas, las 3 que nosotros consideramos son las que se pueden ver a consinuacion.

**Solucion 1:**
   Una manera de solucionar este problema era haciendo que al crear los nodos de la lista, estos tuvieran un atributo el cual al ser creado pedia un numero aleatorio entre 1 y 3, con lo cual luego se tomaria este valor y se determinaria el tipo de casilla, donde 1 seria reto, 2 seria tunel y 3 seria trampa, asi mismo se debia tener otro atributo que llevara el control de la cantidad de casillas de cada tipo, con lo que al seleccionar una casilla de un tipo, esto se registraria, y asi se puede llevar un control de la cantidad de casillas de cada tipo y asi cumplir con la condicion de tener una cierta cantidad de casillas de cada tipo.

**Solucion 2:**
    La segunda alternativa se considero fue crear un array el cual estaria lleno con la proporcionalidad establecida de casillas, y se tomaria este array, se converitiria este array a una lista, la cual con la funcion shuffle de la libreria Collectios, se haria el orden aleatorio, y finalmente se convertiria la lista nuevamente a un array, el cual al crear la lista doblemente enlazada seria accesado, y al atributo de los nodos que guarda el tipo, se le asignaria el tipo de casilla que dice el array, para asi tener una distribucion aleatoria de las casillas, asi como la proporcionalidad adecuada.

**Solucion 3:**
    

**¿Por qué se eligió la opción #?**

Explain