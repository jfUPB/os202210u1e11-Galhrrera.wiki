# Uso de la memoria en la solución planteada

En general, como desarrolladores tenemos la posibilidad de usar, por decirlo de alguna forma, 3 tipos de memoria:
* Estática
* Heap (montículo)
* Stack (pila)

Para la solución, se contempla la idea de utilizar **Heap** y **Stack**

Durante la solución se reserva espacio en el Heap en las siguientes ocasiones:

1. En el programa principal (main) se reserva un espacio de memoria en el Heap para la creación de la lista de eventos. En el método principal se llama al método CreateEventList(), en el que se está reservando un espacio de memoria en el Heap del tamaño de un eventList.
2. En diversos métodos (que serán explicados más adelante), cada vez que se crea un evento, se reserva es pacio de memoria en el Heap para cada uno de los eventos.

## Crear lista de eventos

![Crear lista de eventos en el método main](https://ibb.co/VTFtYJq)

## Agregar un evento

Para agregar eventos, se contemplan 3 casos:

### Agregar un evento en una lista vacía

### Agregar un evento en una lista con un evento

### Agregar un evento a una lista con muchos eventos



