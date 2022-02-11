# Uso de la memoria en la solución planteada

En general, como desarrolladores tenemos la posibilidad de usar, por decirlo de alguna forma, 3 tipos de memoria:
* Estática
* Heap (montículo)
* Stack (pila)

Para la solución, se contempla la idea de utilizar **Heap** y **Stack**

Durante la solución se reserva espacio en el Heap en las siguientes ocasiones:

1. En el programa principal (main) se reserva un espacio de memoria en el Heap para la creación de la lista de eventos. En el método principal se llama al método CreateEventList(), en el que se está reservando un espacio de memoria en el Heap del tamaño de un eventList.
2. En diversos métodos (que serán explicados más adelante), cada vez que se crea un evento, se reserva es pacio de memoria en el Heap para cada uno de los eventos.



