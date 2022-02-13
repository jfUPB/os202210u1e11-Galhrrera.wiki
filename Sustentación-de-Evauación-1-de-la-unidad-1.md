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

Haga click en el link para ver una imagen
[Crear lista de eventos en el método main](https://ibb.co/VTFtYJq)

## Agregar un evento

Para agregar eventos, se contemplan 3 casos:

### Agregar un evento en una lista vacía

Haga click en el link para ver una imagen
[Añadir un evento a una lista vacía](https://ibb.co/GTH3LtT)

Se crea la variable local en el stack que apunta a una dirección en la memoria heap con el evento. Apunta a este mismo evento com head y como last

### Agregar un evento en una lista con un evento

Haga click en el link para ver una imagen
[Agregar un evento a una lista con un evento](https://ibb.co/QQdZVwV)

El last de la lista apunta al nuevo evento en el heap, mientras que el next del evento que ya se encontraba en el heap apunta ahora al nuevo evento creado, cuyo next será Null.

### Agregar un evento a una lista con muchos eventos

Haga click en el link para ver una imagen
[Agregar un evento a una lista con varios eventos](https://ibb.co/yh0J4Yr)

El last de la lista apunta al nuevo evento en el heap, al igual que el next del anterior evento last. El next del nuevo evento será NUll.

## Preguntar por eventos

En este caso, se realiza una búsqueda iterativa sobre la lista de eventos, comenzando desde el primero (head) hasta llegar al último evento (cuyo next será null). Lo que hace el método es imprimir en consola los nombres de cada uno de los eventos.

La variable local eventList se encuentra en el stack, mientras que los eventos se encuentran en el heap.

## Eliminar un evento de la lista

Haga  click en el link para ver una imagen
[Eliminar evento de la lista](https://ibb.co/PWHtgHS)